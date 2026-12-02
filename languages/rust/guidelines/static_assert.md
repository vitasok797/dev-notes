# Static assert

```rust
fn foo<T>() -> usize {
    const { assert!(std::mem::size_of::<T>() == 4); }
    42
}
```
