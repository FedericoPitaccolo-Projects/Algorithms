# Algorithms

University project developed during the course of Algorithms (Laboratorio di Algoritmi). Four exercises, two in C and two in Java, each with its own unit tests and, where required, a written report.

The exercises cover classic data structures and algorithms: a generic sorting library, a skip list, a min-heap, and a graph with Dijkstra's shortest path on real Italian municipality data.

## Repository structure

```text
Algorithms/
├── Ex_1/                     C — generic sorting library
│   ├── src/                  main.c, sort.c, sort.h, unit_test.c
│   ├── Relazione.docx        Report (Italian)
│   └── dati_per_relazione.xlsx
├── Ex_2/                     C — skip list
│   ├── src/                  main_ex2.c, skip_list.c, skip_list.h, Makefile, test_main_ex2.c
│   └── Relazione.docx        Report (Italian)
├── Ex_3/                     Java — min-heap
│   └── src/                  HeapMinimo.java, MainHeapMinimo.java, MainUnitTest.java, UnitTestHeapMinimo.java
├── Ex_4/                     Java — graph + Dijkstra
│   └── src/                  Graph.java, DirectGraph.java, NotOrientedGraph.java, Node.java, Edge.java,
│                             Label.java, HeapMinimo.java, Main.java, UnitTestGraph.java, UnitTestMain.java,
│                             italian_dist_graph.csv
├── skiplist.png              Skip list diagram (Ex_2)
└── UnitTesting.md            Course handout on unit testing (C and Java)
```

## Exercise 1 — Generic sorting library (C)

A generic sorting library that works on `void**` arrays, with the comparison criterion passed as a function pointer.

Two algorithms are provided:

- **Binary Insertion Sort**: an insertion sort where the correct position is found with a binary search instead of a linear scan. Elements are still shifted to the right to make room, as required.
- **Quick Sort**: the canonical algorithm, with three possible pivot choices (`partition_high`, `partition_low`, `partition_rand`), selected at compile time.

`main.c` reads a CSV of records (`id, string, integer, floating_point`), sorts them according to a priority of three fields chosen at runtime (int → string → double, or string → double → int, or double → int → string), and writes the result to `result.csv`.

`unit_test.c` runs four tests per algorithm: null array, array of length 1, already sorted array, randomized array.

Compile and run (from `Ex_1/`):

```bash
gcc -std=c89 -pedantic -Wall src/main.c src/sort.c src/sort.h -o esercizio_1
./esercizio_1 records.csv
```

Unit tests (from `Ex_1/`):

```bash
gcc -std=c89 -pedantic -Wall src/unit_test.c src/sort.c src/sort.h -o unit_test
./unit_test
```

## Exercise 2 — Skip list (C)

An implementation of a skip list with:

- a random level per node (probability 1/2 per level, capped at `MAX_HEIGHT = 100`),
- `insert`, `search`, and `delete`,
- a generic comparator passed at creation time.

The typical use is building a dictionary from a text file and checking which words of a second file are not present.

Compile and run (from `Ex_2/`, requires a POSIX-like `make`):

```bash
make all
./build/main_ex2 dictionary.txt correctme.txt
./build/test_main_ex2
```

## Exercise 3 — Min-heap (Java)

A generic `HeapMinimo<T>` class built on top of an `ArrayList` plus a `Hashtable` (value → index), with a `Comparator<T>` supplied at creation time.

Supported operations: `insert`, `extractMin`, `decrease`, `parentVal`, `leftChildVal`, `rightChildVal`, `dimension`.

Unit tests (JUnit 4) are in `UnitTestHeapMinimo.java`, with `MainUnitTest.java` as the runner.

Run the tests (from `Ex_3/src/`):

```bash
javac *.java
java MainUnitTest
```

Run the demo (from `Ex_3/src/`):

```bash
java MainHeapMinimo
```

## Exercise 4 — Graph and Dijkstra (Java)

A `Graph` abstract class with two concrete subclasses, `DirectGraph` and `NotOrientedGraph`, plus generic `Node`, `Edge` and `Label` classes.

- `dijkstra()` is implemented using `HeapMinimo<Node<T>>` (reused from Exercise 3).
- `Main.java` reads `italian_dist_graph.csv` (Italian municipalities with distances in metres), asks for a departure and a destination city, and prints the shortest distance and path.

Run (from `Ex_4/src/`):

```bash
javac Main.java Edge.java Node.java Graph.java DirectGraph.java NotOrientedGraph.java
java Main italian_dist_graph.csv
```

Unit tests (JUnit 4) are in `UnitTestGraph.java`, with `UnitTestMain.java` as the runner.

Run the tests (from `Ex_4/src/`):

```bash
javac UnitTestMain.java UnitTestGraph.java Graph.java NotOrientedGraph.java Edge.java Node.java Label.java HeapMinimo.java
java UnitTestMain
```

## Unit testing

See [`UnitTesting.md`](UnitTesting.md) for an overview of unit testing in C and Java, as provided by the course.

## Notes

This repository is published to show the code, so it is not meant to be run out of the box: compiled executables and build folders were left out on purpose. The Makefile for Exercise 2 expects a POSIX-like `make` and creates the `build/` directory on its own. The Java exercises require JUnit 4 (`junit-4.12.jar` and `hamcrest-core-1.3.jar`) on the classpath to compile and run the unit tests.

## Authors

- Federico Pitaccolo
- Alberto Pochettino
