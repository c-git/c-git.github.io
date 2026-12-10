+++
title='Conditional Compilation'
date=2022-11-12
updated = 2026-12-09
extra = { series = "Rust" }
taxonomies = { tags = ["Rust"] }
+++

Source: <https://stackoverflow.com/questions/39204908/how-to-check-release-debug-builds-using-cfg-in-rust>

Source: <https://doc.rust-lang.org/reference/conditional-compilation.html#debug_assertions>

Source: <https://doc.rust-lang.org/reference/conditional-compilation.html#the-cfg_attr-attribute>

Allows to have different code compile under different circumstances.

# Example

```rust
#[cfg(debug_assertions)]
fn example() {
    println!("Debugging enabled");
}

#[cfg(not(debug_assertions))]
fn example() {
    println!("Debugging disabled");
}

// Use different files to back module depending on features
#[cfg_attr(feature = "mysql", path = "db_types_mysql.rs")]
#[cfg_attr(
    all(not(feature = "mysql"), feature = "postgres"),
    path = "db_types_postgres.rs"
)]
mod types;

#[cfg_attr(target_arch = "wasm32", allow(dead_code))]
fn not_used_in_wasm(){
    println!("I'm only used outside of WASM)");
}

fn main() {
    if cfg!(debug_assertions) {
        println!("Debugging enabled");
    } else {
        println!("Debugging disabled");
    }

    #[cfg(debug_assertions)]
    println!("Debugging enabled");

    #[cfg(not(debug_assertions))]
    println!("Debugging disabled");
    
    #[cfg(not(target_arch = "wasm32"))]
    not_used_in_wasm();

    example();
}
```
