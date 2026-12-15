# Trie Data Structure Implementation in C++ (Team 2)

A complete C++ implementation of the **Trie (Prefix Tree)** data structure developed as part of the **Fuzetek Autumn Training 2026** (C++ Data Structures Module).

##  Overview
This project implements a case-sensitive Trie supporting efficient word storage, prefix matching, autocomplete suggestions, word counting, and memory-safe node pruning.

## 🚀 Features Implemented
- **Core Operations:** `insert`, `search`, `startsWith`
- **Autocomplete & Enumeration:** `autocomplete(prefix)`, `autocomplete(prefix, limit)`, `getAllWords`
- **Word Management & Statistics:** `countWords` ($O(1)$), `countWordsWithPrefix`, `longestPrefixOf`, `isEmpty`
- **Memory Management & Pruning:** `remove` (with unused branch pruning), `clear`, and leak-free recursive destruction (`~Trie`)

## 👥 Team 2 Task Division
| Team Member | Assigned Module | Methods Implemented |
| :--- | :--- | :--- |
| **Jana Mohamed** *(Team Lead)* | Integration, QA & Task Module | `Task Assignment` + PR Reviews & 13-Test Verification |
| **Member 2** | Memory Management & Setup | `Trie()`, `~Trie()`, `deleteNodes()`, `clear()` |
| **Member 3** | Core Trie Operations | `insert()`, `search()`, `startsWith()` |
| **Member 4** | Autocomplete & Enumeration | `findAllWords()`, `autocomplete()`, `getAllWords()` |
| **Member 5** | Statistics & Prefix Matching | `countWords()`, `isEmpty()`, `countWordsFromNode()`, `countWordsWithPrefix()`, `longestPrefixOf()` |

*(Note: `removeHelper()` and `remove()` are assigned within the team distribution above.)*

## 🛠️ How to Compile & Run
Ensure you have a C++17 compatible compiler (such as `g++`). Run the following command in your terminal:

```bash
g++ -std=c++17 -Wall -Wextra trie.cpp -o trie && ./trie
