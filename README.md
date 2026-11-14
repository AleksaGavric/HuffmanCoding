# Huffman Coding in Java

A coursework implementation of Huffman tree construction and variable-length encoding/decoding using a priority queue and character-frequency table.

## Implementation

`Compression.java` builds a frequency map, repeatedly combines the lowest-frequency nodes, assigns binary tree paths to characters, and reconstructs output by traversing the tree. The sample entry point references `ur.jpg`, `ur.enc`, `ur_dec.jpg` and `freq.txt`.

## Repository status and limitations

**Historical, incomplete coursework snapshot.** The referenced `Huffman` interface and `BinaryIn`/`BinaryOut` classes are not included, and neither is the example input. `javac Compression.java` therefore does not compile this checkout by itself.

The current source also writes the frequency table to a fixed `freq.txt`, writes encoded digits as strings rather than a demonstrated packed-bit format, and needs explicit handling of empty and single-symbol inputs. It is useful for inspecting the algorithm, not as a general-purpose file compressor or a verified lossless file-format implementation.

To restore it, supply or replace the missing I/O abstractions, define a deterministic file format and add round-trip tests before using it on real files. No missing source or benchmark result is invented here.
