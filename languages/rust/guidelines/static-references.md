# Static references: `Box::leak` vs `OnceLock` vs `LazyLock`

In most scenarios where you need to safely create global `'static` references at runtime, **`OnceLock` or `LazyLock` is a better choice than `Box::leak`**, as they provide thread-safe initialization out of the box without extra boilerplate or the risk of accidentally leaking memory inside a loop.

## Comparing approaches with an Application config example

Let's say we need to load configuration settings at runtime and pass them as a `&'static Config` reference across multiple threads.

### 1. `Box::leak`
You allocate memory on the heap yourself and manually "freeze" it, passing the resulting reference around.

```rust
use std::thread;

struct Config {
    host: String,
}

fn main() {
    // 1. Create and "leak" memory at startup
    let config: &'static Config = Box::leak(Box::new(Config {
        host: String::from("127.0.0.1:8080"),
    }));

    // 2. Pass a plain reference to threads (no Arc required)
    let handle = thread::spawn(move || {
        println!("Connecting to {}", config.host);
    });

    handle.join().unwrap();
}
```

### 2. `std::sync::OnceLock`
Allows you to declare a `static` variable and write a value to it once at a specific point in time (for example, after parsing command-line arguments).

```rust
use std::sync::OnceLock;
use std::thread;

struct Config {
    host: String,
}

// Declare an empty global storage
static CONFIG: OnceLock<Config> = OnceLock::new();

fn main() {
    // 1. Initialize at the right moment during runtime
    let config: &'static Config = CONFIG.get_or_init(|| Config {
        host: String::from("127.0.0.1:8080"),
    });

    // 2. Accessible from anywhere via CONFIG.get() or the passed reference
    let handle = thread::spawn(move || {
        println!("Connecting to {}", config.host);
    });

    handle.join().unwrap();
}
```

### 3. `std::sync::LazyLock`
Requires no explicit initialization call in `main`—the data is created automatically the first time the variable is read.

```rust
use std::sync::LazyLock;
use std::thread;

struct Config {
    host: String,
}

// Initialized automatically upon first access
static CONFIG: LazyLock<Config> = LazyLock::new(|| Config {
    host: String::from("127.0.0.1:8080"),
});

fn main() {
    // No manual initialization needed
    let handle = thread::spawn(|| {
        // Initialization happens right here on the first read
        println!("Connecting to {}", CONFIG.host);
    });

    handle.join().unwrap();
}
```

## Key Differences

| Criterion | `Box::leak` | `OnceLock` | `LazyLock` |
| :--- | :--- | :--- | :--- |
| **Global visibility** | No (must pass the reference down) | Yes (`static` variable) | Yes (`static` variable) |
| **Creation timing** | Immediately at the call site | Manually (`set` / `get_or_init`) | Automatically on first read |
| **Mutability (`&mut`)** | Yes (returns `&'static mut T`) | No (only `&'static T`, requires `Mutex`) | No (only `&'static T`, requires `Mutex`) |
| **Loop leak risk** | High (every call consumes memory) | None (initialized strictly once) | None (initialized strictly once) |
| **Error handling** | Easy (build the `Box` before leaking) | Easy (`set` returns a `Result`) | Awkward (closure doesn't return `Result`) |

## Which One Should You Choose?

* **`LazyLock`** — Best when the data doesn't depend on arguments passed to `main()` (e.g., compiled regular expressions, reading environment variables).
* **`OnceLock`** — Ideal when the data depends on runtime parameters (CLI arguments, config files) and initialization might fail.
* **`Box::leak`** — Best reserved for cases where you need an exclusive mutable reference (`&'static mut T`), when the number of created objects is unknown ahead of time (e.g., a parser generating `'static` strings on the fly), or for FFI.
