# Clone data with resource reuse

| **Method** | **Trait** | **Types** | **Usage** | **Reuses dst allocation** |
|---|---|---|---|---|
| [`clone_into`](https://doc.rust-lang.org/std/borrow/trait.ToOwned.html#method.clone_into) | [`ToOwned`](https://doc.rust-lang.org/std/borrow/trait.ToOwned.html) | Borrowed `&T` → `T::Owned` (e.g., `&str` → `String`, `&[T]` → `Vec<T>`) | `src.clone_into(&mut dst)` | Yes |
| [`clone_from`](https://doc.rust-lang.org/std/clone/trait.Clone.html#method.clone_from) | [`Clone`](https://doc.rust-lang.org/std/clone/trait.Clone.html) | `&T` → `T` (same type, e.g., `&String` → `String`) | `dst.clone_from(&src)` | Yes |
| [`to_owned`](https://doc.rust-lang.org/std/borrow/trait.ToOwned.html#tymethod.to_owned) | [`ToOwned`](https://doc.rust-lang.org/std/borrow/trait.ToOwned.html) | `&T` → `T::Owned` (creates a new owned instance) | `let dst = s.to_owned()` | No |
