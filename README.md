# CHIP-8 Emulator (Rust Boilerplate)

## Quick Start
Create the basic structure for a CHIP-8 emulator in Rust. This is not a functioning emulator yet, but sets up the foundation and demonstrates core emulator concepts in Rust.

### Structure
- `src/chip8.rs` — Emulator state: memory, registers, display, stack, and a stub to load ROMs.
- `src/main.rs` — Program entry: creates the emulator, tries to load a ROM, and prints progress.

### How to Run
1. Add (or rename) a CHIP-8 ROM as `YOUR_ROM.ch8` in your project directory (or change the path in `main.rs`).
2. Build and run with cargo:
   ```sh
   cargo run
   ```
3. You should see output showing the emulator scaffold was created and it attempted to load the ROM.

### What’s Next?
- Implement the fetch-decode-execute loop
- Add opcode handling
- Integrate graphics and input (see Rust crates like `minifb` or `pixels`)
- Implement timers and sound

## Learning Resources
- [Cowgod's CHIP-8 Reference](http://devernay.free.fr/hacks/chip8/C8TECH10.HTM)
- [The Rust Programming Language Book](https://doc.rust-lang.org/book/)
- Emulator tutorials (for reference/inspiration):
  - https://josephg.com/blog/building-chip8-in-rust/
  - https://tobiasvl.github.io/blog/write-a-chip-8-emulator/
