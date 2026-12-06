# Data Structures and Algorithms in C++

C++ exercises from 2024, consolidated from 20 separate repositories. Each folder keeps the full commit history of its original repository (merged with `git subtree`).

## Build

Each exercise is a standalone program. From its folder:

```
g++ -std=c++17 *.cpp -o main
./main
```

## Contents

| Folder | Topic |
|---|---|
| **basics/** | |
| [Pointer](basics/Pointer) | Pointers, including function pointers |
| [DynamicMemory](basics/DynamicMemory) | Allocating memory at runtime |
| **searching/** | |
| [LinearSearch](searching/LinearSearch) | Traverse the data set from one end to find a value |
| [BinarySearch](searching/BinarySearch) | Find a target value in a sorted array |
| [FileSearch](searching/FileSearch) | Recursive file search |
| **sorting/** | |
| [BubbleSort](sorting/BubbleSort) | Repeatedly swap adjacent elements in the wrong order |
| [SelectionSort](sorting/SelectionSort) | Move the smallest unsorted element to the front |
| [InsertionSort](sorting/InsertionSort) | Build the sorted array one item at a time |
| [MergeSort](sorting/MergeSort) | Stable divide-and-conquer sort |
| [QuickSort](sorting/QuickSort) | Partition-based comparison sort |
| **data-structures/** | |
| [LinkedList](data-structures/LinkedList) | Nodes connected by pointers |
| [Stack](data-structures/Stack) | LIFO structure |
| [Queue](data-structures/Queue) | FIFO queue and circular queue |
| [BinaryTree](data-structures/BinaryTree) | Nodes with at most two children |
| [AVLTree](data-structures/AVLTree) | Self-balancing binary search tree |
| [HashTable](data-structures/HashTable) | Key-value storage through a hash function |
| **graphs/** | |
| [Graphs](graphs/Graphs) | Vertices and edges |
| [BFS-DFS-Algorithm](graphs/BFS-DFS-Algorithm) | BFS and DFS to find a person record by DNA code |
| **projects/** | |
| [Bank](projects/Bank) | Account balance deposits and withdrawals |
| [LoadBalancer](projects/LoadBalancer) | Distribute incoming traffic across servers |
