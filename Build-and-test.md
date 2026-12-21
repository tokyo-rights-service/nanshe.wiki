# Build and test

Use a current stable Rust toolchain with edition 2024 support. Install the Windows SDK and Visual Studio C++ tools for MSVC, or Xcode Command Line Tools on macOS. For Linux development use a C linker, X11 or Wayland, OpenGL and a desktop file portal. Install system fonts for the languages you use.

Run from the project root.

```sh
cargo fmt --check
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings
cargo run --locked --release
```

To launch with files, append `-- examples/orders.csv` to the last command. To run the larger generated case, use `cargo test --locked million_rows -- --ignored --nocapture`. It writes one million synthetic rows to temporary storage and checks a two-key summary of 700 groups.

## Desktop smoke test

1. Start with **Try sample data**. Expect 108 rows, 9 groups, 2,804 input bytes and 215 output bytes.
2. Switch the language, close and reopen the app. Check the preference, then return to System default.
3. Open a second tab. Change the output format, aggregate again and save to an unused path. Reopen the output to check the header and number of rows.
4. Attempt to export over the source. Check that the source is unchanged.
5. Cancel a large aggregation and confirm the app can run the next one.

Record the operating system, architecture and build when reporting problems. Use a minimal synthetic file that reproduces the problem.
