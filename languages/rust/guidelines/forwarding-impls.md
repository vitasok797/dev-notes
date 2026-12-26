# Forwarding implementations for unsized trait objects

## Code example

```rust
fn print_all(iter: &mut dyn Iterator<Item = i32>) {
    // Works because `&mut dyn Iterator<Item = i32>` itself implements `Iterator`
    for item in iter.filter(|&x| x > 10) {
        println!("{}", item);
    }
}

fn main() {
    let vec = vec![1, 2, 3];
    let mut iter = vec.into_iter().map(|x| x * 10);

    // Type erasure via unsized coercion: `&mut Map<...>` -> `&mut dyn Iterator<Item = i32>`
    print_all(&mut iter);
}
```

## How it works under the hood

Using `&mut dyn Iterator` with `for` loops and iterator adapters relies on bridging `!Sized` trait objects to `Sized` APIs via forwarding implementations:

* **The `Sized` Requirement:** Trait objects (`dyn Iterator`) are Dynamically Sized Types (`!Sized`). They cannot be passed by value into methods that require `Self: Sized` (such as `.map(self)`, `.filter(self)`, `.collect(self)`, or `IntoIterator::into_iter(self)`).
* **The `Sized` Wrapper:** A mutable reference `&mut T` always has a known compile-time size (`Sized`), regardless of whether `T` is `Sized` or `!Sized`.
* **The Blanket Forwarding Implementation:** The standard library implements `Iterator` for `&mut I` where `I: Iterator + ?Sized`, delegating all object-safe (`dyn`-compatible) methods to `(**self)`:

```rust
impl<I: Iterator + ?Sized> Iterator for &mut I {
    type Item = I::Item;

    fn next(&mut self) -> Option<I::Item> {
        (**self).next() // Dynamically dispatches through the vtable
    }

    ...
}
```

* **Zero-Cost Adapter Effect:** The `+ ?Sized` bound allows `I` to be `dyn Iterator`. This lets `&mut dyn Iterator` act as a concrete `Sized` iterator that delegates calls to the underlying trait object.

## Performance nuances: Vtable forwarding vs. `Sized` fallbacks

Because `Self: Sized` methods are excluded from the `vtable`, calling them on `&mut dyn Iterator` falls back to their default implementations on `&mut I`. How `std` structures `Iterator` determines the performance impact:

* **Why `fold`, `try_fold`, `nth`, and `size_hint` are forwarded:**
  * Most `Self: Sized` consumers (`.for_each()`, `.sum()`, `.collect()`, `.count()`) are built on top of `try_fold` / `fold` and `size_hint`. Forwarding these avoids per-element virtual calls—the vtable is crossed once, and the inner loop runs statically.
  * Forwarding `nth` and `advance_by` preserves $O(1)$ skipping for random-access iterators (like slices or ranges) instead of degrading to $O(n)$ virtual `next()` calls.
* **Where performance still degrades:**
  * **Specialized `Sized` consumers:** Methods like `.last()` are `Self: Sized` and fall back to a linear `fold` scan ($O(n)$), losing $O(1)$ optimizations that concrete types like `vec::IntoIter` or `Range` provide.
  * **Per-element `next()` bottlenecks:** Operations that cannot use internal iteration (`try_fold`)—such as `for` loops, `.zip()`, or manual `while let Some(x) = iter.next()`—pay for an indirect vtable call on every single item, blocking inlining and SIMD vectorization.
  * **Erased marker traits:** Casting to `&mut dyn Iterator` erases `ExactSizeIterator` and `TrustedLen`, preventing `collect()` from skipping bounds checks on downstream adapter chains.

## Similar forwarding implementations in `std`

This pattern—implementing a trait for `&mut T` or `Box<T>` with a `?Sized` bound—is used across `std` to let trait objects satisfy generic `T: Trait` bounds (which implicitly require `T: Sized`):

| Trait | Forwarding implementation (`&mut` / `Box`) | Practical benefit |
| :--- | :--- | :--- |
| **`Iterator`** | `impl<I: Iterator + ?Sized> Iterator for &mut I`<br>`impl<I: Iterator + ?Sized> Iterator for Box<I>` | Enables `for` loops and by-value adapters (`.map()`, `.take()`) on `&mut dyn Iterator` and `Box<dyn Iterator>`. |
| **`std::io::Read`** | `impl<R: Read + ?Sized> Read for &mut R`<br>`impl<R: Read + ?Sized> Read for Box<R>` | Allows passing `&mut dyn Read` into generic functions expecting `R: Read` (e.g., `serde_json::from_reader`). |
| **`std::io::Write`** | `impl<W: Write + ?Sized> Write for &mut W`<br>`impl<W: Write + ?Sized> Write for Box<W>` | Allows passing `&mut dyn Write` into formatting macros (`write!`) or serializers expecting `W: Write`. |
| **`Future`** | `impl<F: Future + ?Sized + Unpin> Future for &mut F`<br>`impl<P> Future for Pin<P>` *(where `P::Target: Future`)* | Allows `.await`ing a `Pin<Box<dyn Future>>` or `&mut dyn Future` without knowing the concrete future type. |
| **`FnMut` / `Fn`** | `impl<A, F: ?Sized + FnMut<A>> FnMut<A> for &mut F`<br>`impl<A, F: ?Sized + FnMut<A>, A2> FnMut<A> for Box<F, A2>` | Lets you pass `&mut dyn FnMut()` or `Box<dyn FnMut()>` to higher-order functions taking `F: FnMut()`. |
| **`Hasher`** | `impl<H: Hasher + ?Sized> Hasher for &mut H`<br>`impl<H: Hasher + ?Sized> Hasher for Box<H>` | Enables passing `&mut dyn Hasher` to `Hash::hash(&self, state: &mut H)` where `H: Hasher` is generic. |
