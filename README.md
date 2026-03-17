# List Sorter

This repository contains a deliberately inefficient sorting program written in Brainfuck. It performs a *bogosort* – repeatedly shuffling the list until it happens to be sorted. Obviously this is not suitable for real use, but it satisfies the request for a "project that sorts a list" in a whimsical way.

## How to run

You need a Brainfuck interpreter. Save your list of single‑digit numbers in a file and pipe it into the interpreter:

```
cat numbers.txt | bf bogosort.bf
```

The program will eventually (maybe) output the sorted list.
