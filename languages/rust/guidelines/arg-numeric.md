# Numeric arguments

## `Into<>`

```rust
fn process_number(value: impl Into<i64>) {
    let value: i64 = value.into();
    println!("Processing: {}", value);
}

fn main() {
    let num1: u32 = 42;
    let num2: i64 = 100;
    let num3: u64 = 333;

    process_number(num1); // OK
    process_number(num2); // OK
    // process_number(num3); // Compile error

    let safe_num = i64::try_from(num3).unwrap();
    process_number(safe_num);

    let safe_num: i64 = num3.try_into().unwrap();
    process_number(safe_num);

    let safe_num = num3.try_into().unwrap_or(0_i64);
    process_number(safe_num);
}
```

## `TryInto<>`

```rust
pub fn is_integral_eq<I1, I2>(i1: I1, i2: I2) -> bool
where
    I1: TryInto<i128>,
    I2: TryInto<i128>,
{
    match (i1.try_into(), i2.try_into()) {
        (Ok(c), Ok(t)) => c == t,
        _ => false,
    }
}
```

## `num_traits::PrimInt`

```rust
pub fn is_integral_eq<I1, I2>(i1: I1, i2: I2) -> bool
where
    I1: num_traits::PrimInt,
    I2: num_traits::PrimInt,
{
    match (i1.to_i128(), i2.to_i128()) {
        (Some(lhs), Some(rhs)) => lhs == rhs,
        // Values above i128::MAX can still be compared as u128.
        (None, None) => {
            matches!((i1.to_u128(), i2.to_u128()), (Some(lhs), Some(rhs)) if lhs == rhs)
        }
        _ => false,
    }
}
```
