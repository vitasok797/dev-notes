# Polymorphization

```rust
pub fn write<P: AsRef<Path>, C: AsRef<[u8]>>(path: P, contents: C) -> io::Result<()> {
    fn inner(path: &Path, contents: &[u8]) -> io::Result<()> {
        // Heavy code
        File::create(path)?.write_all(contents)
    }
    inner(path.as_ref(), contents.as_ref())
}
```
