# Trie Data Structure Implementation in C++ (Team 2)

A complete C++ implementation of the **Trie (Prefix Tree)** data structure developed as part of the **Fuzetek Autumn Training 2026** (C++ Data Structures Module).

##  Overview
This project implements a case-sensitive Trie supporting efficient word storage, prefix matching, autocomplete suggestions, word counting, and memory-safe node pruning.

## Features Implemented
- **Core Operations:** `insert`, `search`, `startsWith`
- **Autocomplete & Enumeration:** `autocomplete(prefix)`, `autocomplete(prefix, limit)`, `getAllWords`
- **Word Management & Statistics:** `countWords` ($O(1)$), `countWordsWithPrefix`, `longestPrefixOf`, `isEmpty`
- **Memory Management & Pruning:** `remove` (with unused branch pruning), `clear`, and leak-free recursive destruction (`~Trie`)

## Team 2 Task Division
| Team Member | Assigned Module | Methods Implemented |
| :--- | :--- | :--- |
| **Jana Mohamed** *(Team Lead)* | Word Removal, Pruning & QA | `removeHelper()`, `remove()` + PR Reviews & 13-Test Verification |
| **Mohamed Yasser** | Memory Management & Setup | `Trie()`, `~Trie()`, `deleteNodes()`, `clear()` |
| **Rawda Ibrahim** | Core Trie Operations | `insert()`, `search()`, `startsWith()` |
| **Jana Mohamed** | Autocomplete & Enumeration | `findAllWords()`, `autocomplete(prefix)`, `autocomplete(prefix, limit)`, `getAllWords()` |
| **Jana Mohamed** | Statistics & Prefix Matching | `countWords()`, `isEmpty()`, `countWordsFromNode()`, `countWordsWithPrefix()`, `longestPrefixOf()` |

## How to Compile & Run
Ensure you have a C++17 compatible compiler (such as `g++`). Run the following command in your terminal:

```bash
g++ -std=c++17 -Wall -Wextra trie.cpp -o trie && ./trie
