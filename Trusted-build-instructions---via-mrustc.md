# Build `rustc`

Build `rustc` via https://github.com/devrandom/trust-rust .  This will take 2-3 hours.

Use the instructions in the [Use section](https://github.com/devrandom/trust-rust#use) to put `rustc` in your path.

# Build `cargo`

For now, we have to use the distributed `cargo`, because the mrustc built `cargo` does not support TLS.  FIXME.

Download from https://static.rust-lang.org/dist/cargo-0.19.0-x86_64-unknown-linux-gnu.tar.gz, install and add to path.

# Check out `powersoftau`

```
git clone https://github.com/ebfull/powersoftau
cd powersoftau
```

# Modify `pairing` dependency

Until https://github.com/ebfull/pairing/pull/72 is merged, you have to modify `Cargo.toml`:

```diff
-pairing = "0.13.0"
+pairing = {git="https://github.com/devrandom/pairing.git", rev="rust_1_19_compat"}
```

# Build

`cargo build --release`

The binaries will be in `target/release`