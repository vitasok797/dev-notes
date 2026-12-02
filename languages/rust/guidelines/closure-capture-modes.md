# Closure capture modes

## For non-`Copy` types

| Has `move`? | Action on variable in body | Capture mode | Implemented trait(s) |
| :--- | :--- | :--- | :--- |
| **No** | Read only | By shared reference (`&T`) | `Fn` (+ `FnMut`, `FnOnce`) |
| **No** | Mutate | By mutable reference (`&mut T`) | `FnMut` (+ `FnOnce`) |
| **No** | Consume (move/drop) | By value (`T`) | **`FnOnce` only** |
| **Yes (`move`)** | Read only | By value (`T`) | `Fn` (+ `FnMut`, `FnOnce`) |
| **Yes (`move`)** | Mutate | By value (`T`) | `FnMut` (+ `FnOnce`) |
| **Yes (`move`)** | Consume (move/drop) | By value (`T`) | **`FnOnce` only** |

## For `Copy` types

| Has `move`? | Action on variable in body | Capture mode | Implemented trait(s) | Effect on outer variable |
| :--- | :--- | :--- | :--- | :--- |
| **No** | Read or "Move" (`let y = x`) | By shared reference (`&T`) | `Fn` (+ `FnMut`, `FnOnce`) | Remains intact and usable |
| **No** | Mutate (`x += 1`) | By mutable reference (`&mut T`) | `FnMut` (+ `FnOnce`) | Outer variable is modified |
| **Yes (`move`)** | Read or "Move" (`let y = x`) | By value / copied (`T`) | `Fn` (+ `FnMut`, `FnOnce`) | Remains intact (independent copy) |
| **Yes (`move`)** | Mutate (`x += 1`) | By value / copied (`T`) | `FnMut` (+ `FnOnce`) | Outer variable is **not** modified |

[Closure types](https://doc.rust-lang.org/reference/types/closure.html) \
[Closure types / Shared prefix](https://doc.rust-lang.org/reference/types/closure.html#shared-prefix) \
[Closure types / Rightmost shared reference truncation](https://doc.rust-lang.org/reference/types/closure.html#rightmost-shared-reference-truncation)
