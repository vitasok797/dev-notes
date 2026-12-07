# Generic ref arguments


| **Approach** | **Signature** | **When to use** |
|---|---|---|
| **Direct reference** | `arg: &T` (where `T: Trait`) | When you need to work with the type `T` itself through its trait methods |
| **Dynamically sized** | `arg: &T` (where `T: Trait + ?Sized`) | When you need to accept both `&String` and `&str` directly without `AsRef` |
| **`AsRef`** | `arg: P` (where `P: AsRef<Target>`) | When you need a specific reference type inside the function (e.g., `&Path` or `&[u8]`) |
| **Mutable reference** | `arg: &mut T` or `P: AsMut<Target>` | When the data needs to be modified in place |
