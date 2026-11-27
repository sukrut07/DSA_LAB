# DSA_LAB

Data Structures and Algorithms (DSA) laboratory assignments implemented in C++.

## Assignments Overview

| File | Topic | Data Structure / Algorithm | Description |
| --- | --- | --- | --- |
| [`assignment1.cpp`](./assignment1.cpp) | Ticket Booking System | 1D Array | Menu-driven seat booking, cancellation, and availability display for 10 seats (`1–10`). |
| [`assignment2.cpp`](./assignment2.cpp) | Vehicle Parking Lot | Hash Table (Linear Probing) | 10-slot parking lot using `carNumber % 10` hashing with linear probing to park, search, and display vehicles. |
| [`assignment3.cpp`](./assignment3.cpp) | Phone Book Management | Merge Sort & Sentinel Search | Sorts contacts alphabetically by name using Merge Sort, searches with Sentinel Linear Search, and inserts missing contacts in sorted order (up to 50 entries). |
| [`assignment4a.cpp`](./assignment4a.cpp) | Infix to Postfix Conversion | Stack (`std::stack`) | Converts infix expressions containing alphanumeric operands, parentheses, and `+ - * / % ^` operators to postfix notation. |
| [`assignment4b.cpp`](./assignment4b.cpp) | *Pending* | — | Currently an empty placeholder file. |
| [`assignment4c.cpp`](./assignment4c.cpp) | Stack Implementation | Singly Linked List | Menu-driven dynamic stack supporting `push`, `pop`, `peek`, `display`, and node cleanup on exit. |
| [`assignment5a.cpp`](./assignment5a.cpp) | Call Log Management System | Singly Linked List | Stores caller name, phone number, and call duration; supports adding, displaying, searching, and deleting call records. |
| [`assignment5b.cpp`](./assignment5b.cpp) | Train Reservation System | Doubly Linked List | Stores PNR, passenger name, age, train number, and seat number; supports adding, forward/backward traversal, searching, and cancelling by PNR. |
| [`assignment5c.cpp`](./assignment5c.cpp) | Music Playlist Management | Circular Singly Linked List | Stores song ID, title, artist, and duration (`mm:ss`); supports adding, displaying, circularly advancing to the next song, searching, and deleting by ID. |
| [`assignment6.cpp`](./assignment6.cpp) | Service Request System | Circular Queue (Array) | Fixed-size (`SIZE = 5`) circular queue managing customer service requests (`id`, `customer`, `issue`) with add, resolve, peek, and display operations. |
| [`assignment7.cpp`](./assignment7.cpp) | Shopping Mall Queue System | Deque (Input & Output Restricted) | Circular array-based `Deque` (`SIZE = 5`) demonstrating `InputRestrictedDeque` (rear insertion; front/rear deletion) and `OutputRestrictedDeque` (front/rear insertion; front deletion). |
| [`assignment8.cpp`](./assignment8.cpp) | Student Record Management | Binary Search Tree (BST) | BST keyed by student roll number supporting insertion, inorder/preorder/postorder traversals, min/max lookup, search, inorder predecessor/successor, and deletion. |
| [`assignment9.cpp`](./assignment9.cpp) | Delivery Route System | Undirected Graph (BFS & DFS) | Adjacency-list graph over 6 locations (`Warehouse` to `Customer`) demonstrating adjacency list display, shortest path via BFS, all simple routes via DFS, and full DFS traversal. |

## Prerequisites

- A C++ compiler supporting C++11 or later (e.g., `g++` or `clang++`).

## Build & Run

Compile any assignment file from the repository root and run the resulting executable:

```bash
g++ -std=c++17 assignment1.cpp -o assignment1
./assignment1
```

Replace `assignment1.cpp` and `assignment1` with any other assignment filename (for example, `assignment8.cpp`).

### Notes

- `assignment1.cpp` through `assignment7.cpp` (excluding `assignment4b.cpp`) provide interactive CLI prompts or menus.
- `assignment8.cpp` and `assignment9.cpp` execute predefined demonstration datasets in `main()`.
