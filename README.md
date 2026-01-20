## Usage:
grepbrowsercache <search_term> [-C N |--context N] [start_directory]

## Description:
Search recursively (case-insensitive) under start_directory
Set your browser's cache directory under Config, DIR="..."

## Features:
- Lists files when the -C option is not specified
- Lists & group context lines when the -C option is specified
- Limits characters before and after match to avoid printing long one-liners (TXT_AROUND)
- Limits context lines length (TXT_CTXMAX)
- Trims leading spaces & tabs from output
- Treats binary files as text

## Options:
-C N, --context N   Show N lines of context around matches (grouped by file)
-h, --help          Show this help

## Examples:
  grepbrowsercache "search_term"
  grepbrowsercache "search_term" "/other/directory"
  grepbrowsercache "search_term" -C 5
  grepbrowsercache "search_term" -C 5 "/other/directory"

## Installation:
Place this in /usr/local/bin/
chmod +x /usr/local/bin/grepbrowsercache
