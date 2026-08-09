# Rust-OS

A small x86_64 operating system built from scratch, following [Phil Opp's "Writing an OS in Rust"](https://os.phil-opp.com/) blog series.

I'm doing this to actually understand how an OS works below the abstractions I normally take for granted, and to get more comfortable with Rust along the way. No tutorial hand-holding after the fact, I'm implementing each post myself, reading the source, and taking notes on what confused me.

## What's implemented so far

- [x] Freestanding binary (no std, custom entry point)
- [ ] Minimal bootable kernel (VGA text buffer output)
- [ ] VGA text mode driver with a proper `Writer`
- [ ] CPU exceptions / interrupt handling
- [ ] Double faults & a guard page for the kernel stack
- [ ] Hardware interrupts (PIC, keyboard input)
- [ ] Paging & memory management
- [ ] Heap allocation
- [ ] Async/await, cooperative multitasking

I'll keep this list updated as I go. Don't expect it to move fast, this is a side project.

## Running it

```sh
cargo run
```

This builds the kernel and boots it in QEMU. You'll need:

- A nightly Rust toolchain
- `bootimage` (`cargo install bootimage`)
- QEMU

## Testing

```sh
cargo test
```

Tests run inside QEMU too, using a custom test framework, no `std`, so no built-in test harness.

## Notes

Each major step lives in its own commit (sometimes a branch) so the history roughly tracks the blog series' post order. If you're also working through the series, the commit log might be more useful than the code itself.

This is a learning project, not a production kernel. Expect rough edges.
