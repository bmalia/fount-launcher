# Fount
Fount is a work-in-progress lightweight launcher backend for Linux systems. It's designed to be fast and efficient, while also being portable enough to wire into any frontend you need.

## Features
- Automatic indexing and merging of application entries
- Communication with frontends over Unix sockets via JSON RPC
- Custom, JSON-defined launcher entry support

## Project Structure
The project is structured into 2 crates:
- `fount-core`: The library crate that handles the core functionality of the launcher. (crates/fount-core)
- `fount-daemon`: The application crate that handles threading and forntend communication. (main crate in workspace)

The daemon crate depends on the core crate, so if you're planning on using the launcher alone, you only need to pull the daemon crate.

## Installing
Fount requires `cargo` to build and compile, but has no other dependencies.
### From source
Clone the repository, then run `cargo build --release` in the root of the
