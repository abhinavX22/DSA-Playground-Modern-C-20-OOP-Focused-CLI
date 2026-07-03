# DSA Playground

![CMake Test](https://github.com/abhinavX22/DSA-Playground-Modern-C-20-OOP-Focused-CLI/actions/workflows/cmake-test.yml/badge.svg)

> A modern C++20 command-line application for exploring, implementing, and testing fundamental Data Structures through an interactive interface.

---

## Overview

**DSA Playground** is a modular C++20 application designed to provide an interactive environment for learning, experimenting with, and validating core data structures.

The project follows modern software engineering practices including modular architecture, automated testing, continuous integration, and cross-platform builds. It serves as both a learning resource and a demonstration of clean C++ project organization.

---

## Features

### Implemented Data Structures

- Dynamic Array
- Singly Linked List
- Stack
- Queue
- Binary Search Tree
- Undirected Graph
  - Breadth First Search (BFS)
  - Depth First Search (DFS)

### Engineering Highlights

- Modern **C++20**
- Interactive Command Line Interface
- Modular architecture with separate header and source files
- Namespace-based organization (`dsa::`)
- Unit testing using **GoogleTest**
- Cross-platform builds with **CMake**
- Automated Continuous Integration using **GitHub Actions**
- Well-structured project layout for scalability

---

## Technologies Used

- C++20
- Standard Template Library (STL)
- CMake
- GoogleTest
- Git
- GitHub Actions

---

## Project Structure

```
DSA-Playground/
│
├── include/
│   ├── array.h
│   ├── linked_list.h
│   ├── stack.h
│   ├── queue.h
│   ├── bst.h
│   └── graph.h
│
├── src/
│   ├── array.cpp
│   ├── linked_list.cpp
│   ├── stack.cpp
│   ├── queue.cpp
│   ├── bst.cpp
│   ├── graph.cpp
│   └── main.cpp
│
├── tests/
│   └── GoogleTest test cases
│
├── screenshots/
│   └── demo.png
│
├── .github/
│   └── workflows/
│       └── cmake-test.yml
│
├── CMakeLists.txt
├── README.md
└── LICENSE
```

---

## Getting Started

### Prerequisites

- CMake 3.10 or later
- C++20 compatible compiler
  - GCC
  - Clang
  - MSVC
- Git

GoogleTest is automatically downloaded during configuration using CMake FetchContent.

---

## Build Instructions

Clone the repository:

```bash
git clone https://github.com/abhinavX22/DSA-Playground-Modern-C-20-OOP-Focused-CLI.git

cd DSA-Playground-Modern-C-20-OOP-Focused-CLI
```

Create the build directory:

```bash
mkdir build
cd build
```

Configure the project:

```bash
cmake ..
```

Build:

```bash
cmake --build .
```

Run:

Windows

```bash
./Debug/dsa_playground.exe
```

Linux/macOS

```bash
./dsa_playground
```

---

## Running Tests

Execute all unit tests:

```bash
ctest -V
```

or

```bash
cmake --build . --target test
```

---

## Supported Operations

### Dynamic Array

- Insert
- Delete
- Update
- Search
- Display

### Singly Linked List

- Insert at beginning
- Insert at end
- Delete node
- Search
- Traverse

### Stack

- Push
- Pop
- Peek
- Display

### Queue

- Enqueue
- Dequeue
- Front
- Display

### Binary Search Tree

- Insert
- Delete
- Search
- Inorder Traversal
- Preorder Traversal
- Postorder Traversal

### Graph

- Add Vertex
- Add Edge
- BFS Traversal
- DFS Traversal

---

## Software Engineering Practices

This project demonstrates:

- Modular C++ project organization
- Object-Oriented Design
- Header/source separation
- Clean namespace usage
- Unit Testing
- Continuous Integration
- Cross-platform development
- Maintainable project structure

---

## Future Enhancements

- AVL Tree
- Red-Black Tree
- Trie
- Min Heap / Max Heap
- Hash Table
- Priority Queue
- Disjoint Set Union (Union Find)
- Dijkstra's Algorithm
- Topological Sort
- Generic Template-based Data Structures
- Performance Benchmarking
- Memory Usage Analysis

---

## Why This Project?

This project was developed to strengthen practical understanding of Data Structures while following modern C++ software engineering practices.

Rather than implementing isolated examples, the goal was to build a structured, extensible application that demonstrates clean architecture, testing, and maintainability similar to production-quality software.

---

## Author

### Abhinav Anand

## Contributing

Contributions are welcome.

If you would like to improve the project by adding new data structures, algorithms, optimizations, or documentation, feel free to fork the repository and submit a pull request.

---

## License

This project is licensed under the MIT License.

See the LICENSE file for more details.

---

⭐ If you found this project useful, consider giving it a star on GitHub.
