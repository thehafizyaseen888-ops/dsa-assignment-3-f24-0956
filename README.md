# DSA Assignment 3: Ride-Hailing Dispatch System

## Student Information
* **Full Name:** Muhammad Yaseen
* **Roll Number:** F24-0956
* **Assignment:** ASSIGNMENT 3 — Implementation of Data Structures in Real-World Systems (Post-Midterm)
* **Course:** Data Structures and Algorithms (C++)
* **Institution:** University of Haripur — Department of Information Technology[cite: 1, 2]

## Personalized Parameters
* **RR:** `56` (last two digits of roll number)
* **T:** `5` (tens digit of RR)
* **U:** `6` (units digit of RR)
* **Assigned System:** Ride-Hailing Dispatch System (for U = 6)
* **Number of Records (N):** `8 + (56 % 5) = 9` records (`5601` to `5609`)
* **VIP Record ID:** `5699` (Priority `1`)
* **Existing SearchID:** `((56 % 9) + 1)` -> `5603`
* **MissingID:** `5600`[cite: 2, 4, 5]

## Project Description
A menu-driven C++ application simulating a **Ride-Hailing Dispatch System** using custom-implemented data structures and search/sorting algorithms without using STL containers or pre-built library routines[cite: 2, 4, 5].

## Implemented Data Structures & Operations
* **Part 1 — Queue (Singly Linked List):** `enqueue()`, `dequeue()`, `front()`, `isEmpty()`, `display()`, queue size/front/rear tracking after dequeues, and empty-queue dequeue handling[cite: 5, 6].
* **Part 2 — Priority Queue (Sorted Singly Linked List):** Priority-ordered insertion (`1` = Highest, `2` = Medium, `3` = Normal) preserving FIFO order for equal priorities, display after every insertion, and full serving order output[cite: 5, 6].
* **Part 3 — Deque (Doubly Linked List):** `insertFront()`, `insertRear()`, `deleteFront()`, `deleteRear()`, `display()`, inserting `N` records at rear, inserting VIP (`5699`) at front, deleting most recent record from rear, and demonstrating operations on both ends[cite: 5, 6].
* **Part 4 — Searching & Sorting on Arrays:** Linear Search for existing (`5603`) and missing (`5600`) IDs with comparison counts, custom ascending sort by ID, and custom Binary Search displaying `low`, `mid`, `high` at each iteration along with comparison counts[cite: 5, 6, 7].

## Compilation & Running Instructions
1. Open a terminal in the `DSA-Assignment-3-F24-0956` repository root.
2. Compile the source code using `g++`:
   ```bash
   g++ -std=c++11 -Wall -Wextra Source_Code/Assignment3.cpp -o Assignment3
