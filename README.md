# Tiny Search

A minimal implementation of ripgrep in rust that searches for a query string within a file and prints matching lines.

## Features

- Case-sensitive search(default).
- Case-insensitive search(via IGNORE_CASE=1 environment variable).
- Exact line matching like ripgrep.
- Simple CLI interface.

## Output Format

Prints full matching lines exactly as they appear in the file:

```text
safe, fast, productive.
```

no line numbers, no file paths, no extra formatting - just raw matching lines.

## Quick Start

### 1. Clone and Build

```bash
git clone https://github.com/subhadeep-sengupta/tinysearch.git
cd tinysearch
cargo build
```

### 2. Basic Case-sensitive search

```bash
./target/release/tinysearch "duct" /path/to/file.txt
```

### 3. Case-insensitive search

```bash
IGNORE_CASE=1 ./target/release/tinysearch "RuSt" /path/to/file.txt
```

## Usage

```text
tinysearch <query> <file_path>
```

## Arguments

- query: String
- file_path: String

## Environment variables

- IGNORE_CASE=1: Enable Case-insensitive matching.
  ##Example
  Given example.txt:

```text
Rust:
safe, fast, productive.
Pick three.
Duct tape.
```

```bash
# Case-sensitive - finds "duct"
tinysearch "duct" example.txt
# Output: safe, fast, productive.

# Case-insensitive - finds "Rust" variations
IGNORE_CASE=1 tinysearch "rUsT" example.txt
# Output:
# Rust:
# Trust me.
```

## Architecture

- src/lib.rs: Core search logic search() and search_case_insensitive()
- src/main.rs: CLI parsing, file reading and result printing.
- Unit tests for both Case-sensitive and Case-insensitive matching.

## Building from source

```bash
git clone https://github.com/subhadeep-sengupta/tinysearch.git
cd tinysearch
cargo test     # Run tests
cargo build --release
```

Binary will be at ./target/release/tinysearch .
