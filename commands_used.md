
# Command Reference — Linux Command Project

Quick reference for commands used during the department-search exercise.

## Navigation
- `pwd` — show current directory
- `ls`, `ls -la` — list files (including hidden)
- `cd <path>` — change directory

## Files & Directories
- `mkdir <name>` — create directory
- `touch <file>` — create empty file
- `rm`, `rm -r` — remove file or directory tree
- `cat <file>` — print file contents
- `nano <file>` — edit in terminal

## Search
- `find . -type f` — list all files under current path
- `find . -name "pattern"` — match by filename
- `grep "text" file` — search within a file
- `grep -r "text" .` — recursive search

## Text Processing
- `head`, `tail` — first/last lines
- `wc -l`, `wc -w` — line/word counts
- `sort`, `uniq` — order and deduplicate lines
- `tr` — transform characters

## Version Control (optional)
- `git status`, `git add .`, `git commit -m "message"`, `git push`

These commands supported the full assignment workflow from setup through verification.
