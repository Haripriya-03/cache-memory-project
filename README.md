# Set-Associative Cache Memory Simulator

## 📌 Project Overview

This project implements a **Set-Associative Cache Memory Simulator** using C++. It simulates the behavior of cache memory by processing a sequence of memory addresses and determining whether each memory access results in a cache hit or a cache miss.

The simulator uses the **Least Recently Used (LRU) replacement policy** to manage cache blocks and follows a **Write-Back policy** for handling write operations.

The program reads memory access addresses from an input file (`input1.txt`), converts hexadecimal addresses into binary, and divides them into tag, set index, and block offset fields to simulate cache operations.

## ⚙️ Features

- Supports configurable cache size, block size, and associativity.
- Implements Set-Associative Cache Mapping.
- Converts hexadecimal memory addresses into binary.
- Divides addresses into:
  - Tag bits
  - Set index bits
  - Block offset bits
- Identifies cache hits and cache misses.
- Implements the Least Recently Used (LRU) replacement policy.
- Maintains valid bits and dirty bits for cache blocks.
- Supports read and write memory operations.
- Implements the Write-Back cache policy.
- Calculates and displays cache hit rate.

## 🛠️ Technologies Used

- **Programming Language:** C++
- **File Handling:** C++ `ifstream`
- **Data Structures:** Arrays, Vectors, Strings, and Bitsets
- **Concepts:** Computer Architecture and Cache Memory Organization

## 📂 Project Structure

```text
Cache-Memory-Simulator/
│
├── main.cpp       # C++ implementation of cache simulator
├── input1.txt     # Input memory address trace
└── README.md      # Project documentation
```

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the project directory

```bash
cd Cache-Memory-Simulator
```

### 3. Compile the C++ program

```bash
g++ main.cpp -o cache_simulator
```

### 4. Run the program

```bash
./cache_simulator
```

**Note:** Make sure `input1.txt` is present in the same directory as the executable.

## 📥 Input Format

The program accepts three configuration parameters through standard input:

1. Block Size
2. Associativity
3. Cache Size

Example:

```text
16 2 256
```

The program also reads memory access traces from `input1.txt`.

Each input line represents a memory access containing an operation indicator and a hexadecimal memory address.

## 📊 Output

The simulator displays the following statistics:

- Total number of memory addresses processed.
- Number of read operations.
- Total number of cache hits.
- Total number of cache misses.
- Number of read hits.
- Number of write hits.
- Overall cache hit rate (percentage).

Example output:

```text
number of addresses : 100
number of reads : 60
number of hits : 75
number of misses : 25
raedhits : 45
writehits : 30
75
```

*The above values are illustrative.*

## 🧠 Concepts Implemented

### 1. Set-Associative Mapping
The cache is divided into multiple sets, with each set containing a fixed number of cache blocks (ways).

### 2. LRU Replacement Policy
When a cache miss occurs and a set needs a replacement, the Least Recently Used block is selected for replacement.

### 3. Write-Back Policy
Modified cache blocks are marked using dirty bits. A dirty block is written back to main memory when it is replaced.

### 4. Valid and Dirty Bits
- **Valid Bit:** Indicates whether a cache block contains valid data.
- **Dirty Bit:** Indicates whether a cache block has been modified.

## 🎯 Learning Outcomes

- Understanding cache memory organization.
- Implementing set-associative cache mapping.
- Understanding cache hit and miss behavior.
- Implementing LRU replacement.
- Understanding write-back cache management.
- Analyzing cache performance using hit rate.



# cache-memory-project![table](https://user-images.githubusercontent.com/99583405/201537991-71b3cb64-c1ec-4334-a727-9dd11e85c547.png)
![bargraph](https://user-images.githubusercontent.com/99583405/201538015-028699ad-9ce3-45e7-8390-d4afdca54ec0.png)
