#!/usr/bin/env python3
"""
file_challenge.py
Reads a user-supplied file, transforms every line
(upper-case + prefix), and writes the result to a new file.
Robustly handles common file-system errors.
"""

import os
import sys
from pathlib import Path


def transform_line(line: str) -> str:
    """Simple transformation: prefix + upper-case."""
    return f"MODIFIED: {line.upper()}"


def process_file(in_path: Path, out_path: Path) -> None:
    """
    Read `in_path`, transform each line, write to `out_path`.
    All file operations are wrapped in try/except/finally.
    """
    in_file = out_file = None
    try:
        in_file = open(in_path, "r", encoding="utf-8")
        out_file = open(out_path, "w", encoding="utf-8")

        for line in in_file:
            out_file.write(transform_line(line))

    except FileNotFoundError:
        print(f"❌  Error: '{in_path}' does not exist.", file=sys.stderr)
    except PermissionError:
        print(f"❌  Error: Permission denied accessing '{in_path}' or '{out_path}'.", file=sys.stderr)
    except OSError as err:
        print(f"❌  I/O Error: {err}", file=sys.stderr)
    else:
        print(f"✅  Successfully created '{out_path}'.")
    finally:
        # Always close handles, even on failure
        if in_file:
            in_file.close()
        if out_file:
            out_file.close()


def main() -> None:
    """Ask user for filename and trigger processing."""
    filename = input("Enter the file to read: ").strip()
    if not filename:
        print("❌  No filename provided. Exiting.")
        return

    in_path = Path(filename)
    out_path = in_path.with_stem(in_path.stem + "_modified")

    process_file(in_path, out_path)


if __name__ == "__main__":
    main()
