# Binary Search Tree and Word Context

## Project Overview

A Java coursework project containing a consumer-record binary search tree and a console utility that finds a word
in a text file and prints nearby context.

## Features and Flow

- `BSTClass` stores `Consumer` records and provides searches, insertions, deletion, range queries, min/max lookup,
  and file read/write operations.
- `WordContext` asks for a text-file name and a search word, indexes word positions, and prints occurrences with
  up to two neighboring words on either side.
- The word-context input must contain at least five words; the program appends `.txt` to the supplied name.

## Technology Stack

- Java; the NetBeans Ant project configuration targets Java 8 source and bytecode.
- Standard Java collections and file I/O; no external libraries or database are configured.

## Repository Structure

- `Cse202P2/src/proje2/`: `BSTClass`, `Consumer`, and `WordContext`.
- `Cse202P2/yunus.txt`: sample text input.
- `Cse202P2/build.xml` and `Cse202P2/nbproject/`: NetBeans/Ant project configuration.
- `LICENSE`: repository license.

## Setup and Run

Install a JDK. From `Cse202P2`, compile and launch either console entry point:

```sh
mkdir -p build/classes
javac -encoding UTF-8 -d build/classes src/proje2/*.java
java -cp build/classes proje2.WordContext
```

For the tree exercise, run `java -cp build/classes proje2.BSTClass`. No automated test sources or dependency
installation steps are included.

## Architecture and Integrations

The tree is an in-memory structure of linked `Consumer` nodes. The word-context utility reads a local UTF-8 file
and keeps an in-memory map from normalized words to their positions. No service or network access is used.

## Roadmap and Known Limitations

- The word normalizer removes a limited set of punctuation; tokenization and case handling are not a full NLP
  pipeline.
- The programs are console exercises and have no automated tests.
- No TODO/FIXME markers were found in the tracked source.

## Verification Required

The checked-in history is a single initial snapshot. Java runtime versions newer than the configured Java 8
language level have not been specified by the project.
