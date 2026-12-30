# Huffman Coding in Java

A coursework implementation of Huffman tree construction and variable-length encoding/decoding using a priority queue and character-frequency table.

## Implementation

`Compression.java` builds a frequency map, repeatedly combines the lowest-frequency nodes, assigns binary tree paths to characters, and reconstructs output by traversing the tree. The sample entry point references `ur.jpg`, `ur.enc`, `ur_dec.jpg` and `freq.txt`.

## Notes

`Compression.java` uses the course-provided `Huffman` interface and the `BinaryIn`/`BinaryOut` helper classes, which live outside this repository. The example input files (`ur.jpg`, `freq.txt`) are not included. The implementation writes the frequency table to a fixed `freq.txt` and writes encoded digits as strings.
