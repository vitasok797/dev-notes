# Match iterator sequence

```rust
let s = "111;222";
let mut split_it = s.split(';');

let (Some(s1), Some(s2), None) = (split_it.next(), split_it.next(), split_it.next()) else {
    panic!("Do not match");
};

println!("{s1:?} {s2:?}");
```
