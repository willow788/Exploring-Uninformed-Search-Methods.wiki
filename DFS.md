# 🌳 Depth-First Search (DFS)

<div align="center">

**Stack-based deep graph traversal**

![DFS](https://img.shields.io/badge/Algorithm-DFS-green? style=for-the-badge)
![Complexity](https://img.shields.io/badge/Space-O(h)-orange?style=for-the-badge)

</div>

---

## 📖 What is DFS?

**Depth-First Search (DFS)** is a graph traversal algorithm that explores as far as possible along each branch before backtracking.  It uses a **stack** (Last-In-First-Out) data structure, either explicitly or through recursion.

### 🎯 Key Characteristics

- **Data Structure:** Stack (LIFO) or recursion
- **Exploration Strategy:** Deep before wide
- **Implementation:** Recursive or iterative
- **Space Complexity:** O(h) where h is the maximum depth/height
- **Time Complexity:** O(V + E) where V is vertices and E is edges
- **Completeness:** Not guaranteed for infinite graphs
- **Optimal:** No (doesn't guarantee shortest path)

---

## 🧠 How DFS Works

### Algorithm Steps

1. **Start** at the initial node
2. **Mark** the current node as visited
3. **Process** the current node
4. **Recursively visit** the first unvisited neighbor
5. **Backtrack** when no unvisited neighbors remain
6. **Repeat** until all reachable nodes are visited

### Visual Example

```
Graph:      A
           / \
          B   C
         / \   \
        D   E   F

DFS Order: A → B → D → E → C → F
(assuming left-to-right child ordering)
```

The algorithm dives deep into one path before exploring alternatives.

---

## 💻 Three-Tier Implementation

This repository provides **three progressive implementations** of DFS:

### 1️⃣ Minimal Python Code

**Location:** `DEPTH FIRST SEARCH/minimal Python code/`

**Clean, recursive implementation:**

```python
def dfs(graph, node, visited=None):
    if visited is None: 
        visited = set()
    
    visited.add(node)
    print(f"Visiting:  {node}")
    
    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)
    
    return visited
```

**Features:**
- ✅ Pure algorithm focus
- ✅ No external dependencies
- ✅ Easy to understand
- ✅ Perfect for learning

---

### 2️⃣ DFS with Console Visuals

**Location:** `DEPTH FIRST SEARCH/DFS with Visuals/Python code/`

**Enhanced with execution traces:**

```python
def dfs_visual(graph, node, visited=None, stack=None):
    if visited is None:
        visited = []
        stack = []
    
    print(f"Visiting node: {node}")
    visited.append(node)
    
    for neighbor in graph[node]:
        if neighbor not in visited:
            stack.append(neighbor)
    
    print(f"Stack: {stack}")
    print(f"Visited: {visited}")
    print("-----")
    
    if stack:
        next_node = stack.pop()
        dfs_visual(graph, next_node, visited, stack)
```

**Sample Output:**
```
Visiting node: A
Stack: ['C', 'B']
Visited: ['A']
-----
Visiting node: B
Stack: ['C', 'E', 'D']
Visited: ['A', 'B']
-----
```

**Features:**
- ✅ Step-by-step traces
- ✅ Stack visualization
- ✅ Execution flow clarity
- ✅ Console-based output

---

### 3️⃣ DFS with Matplotlib Animation

**Location:** `DEPTH FIRST SEARCH/DFS using Matplotlib/Python code/`

**Beautiful animated visualization:**

**Features:**
- ✅ Real-time graph visualization
- ✅ Color-coded node states
- ✅ NetworkX integration
- ✅ Smooth animations
- ✅ Professional styling

**Color Legend:**
- 🟠 **Amber/Orange** - Current node being processed
- 🟢 **Green** - Visited nodes
- 🔵 **Blue** - Nodes in the frontier (stack)
- ⚫ **Gray** - Unvisited nodes

**Dependencies:**
```bash
pip install matplotlib networkx
```

---

## 🚀 Running DFS

### Minimal Implementation

```bash
cd "DEPTH FIRST SEARCH/minimal Python code"
python main.py
```

### Console Visualization

```bash
cd "DEPTH FIRST SEARCH/DFS with Visuals/Python code"
python main.py
```

### Matplotlib Animation

```bash
cd "DEPTH FIRST SEARCH/DFS using Matplotlib/Python code"
python main.py
```

---

## 🎯 Use Cases

DFS excels at:

### ✅ Optimal Applications

- 🔍 **Path Finding** - Finding any path (not necessarily shortest)
- 🔄 **Cycle Detection** - Detecting loops in graphs
- 🌲 **Topological Sorting** - Ordering dependencies
- 🧩 **Maze Solving** - Finding exits in mazes
- 🎮 **Game Trees** - Chess, checkers, tic-tac-toe
- 🗂️ **File System Traversal** - Directory exploration
- 🧬 **Backtracking Problems** - N-Queens, Sudoku

### ⚠️ Limitations

- ❌ Doesn't guarantee shortest path
- ❌ Can get stuck in infinite branches
- ❌ May use excessive stack space for deep graphs
- ❌ Not optimal for breadth-oriented problems

---

## 🔬 Algorithm Analysis

### Time Complexity

- **All Cases:** O(V + E)
  - V = number of vertices (nodes)
  - E = number of edges (connections)
  - Each node visited once
  - Each edge explored once

### Space Complexity

- **Recursive:** O(h) for call stack
  - h = maximum depth of recursion
- **Iterative:** O(h) for explicit stack
- **Visited Set:** O(V)

### Best vs Worst Case

| Scenario | Stack Depth |
|----------|-------------|
| Balanced Tree | O(log V) |
| Skewed Tree/Chain | O(V) |
| Cyclic Graph | O(V) |

---

## 🆚 DFS Variants

### Recursive DFS (Most Common)

```python
def dfs_recursive(graph, node, visited):
    visited.add(node)
    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs_recursive(graph, neighbor, visited)
```

**Pros:** Simple, elegant
**Cons:** Stack overflow risk for deep graphs

---

### Iterative DFS (Explicit Stack)

```python
def dfs_iterative(graph, start):
    stack = [start]
    visited = set()
    
    while stack: 
        node = stack.pop()
        if node not in visited: 
            visited.add(node)
            stack.extend(reversed(graph[node]))
    
    return visited
```

**Pros:** No recursion limit
**Cons:** Slightly more complex

---

### DFS with Path Tracking

```python
def dfs_path(graph, start, goal, path=None):
    if path is None:
        path = []
    
    path = path + [start]
    
    if start == goal:
        return path
    
    for neighbor in graph[start]:
        if neighbor not in path:
            newpath = dfs_path(graph, neighbor, goal, path)
            if newpath:
                return newpath
    
    return None
```

**Use:** Finding a specific path from start to goal

---

## 💡 Key Insights

### When to Use DFS

- 🎯 Finding **any solution** (not necessarily optimal)
- 🌲 Working with **tree structures**
- 🔍 **Deep searches** where target is far from start
- 🧩 **Backtracking** problems
- 🗂️ **Topological sorting** needed
- 💾 **Memory constrained** (compared to BFS on wide graphs)

### When NOT to Use DFS

- ❌ Need **shortest path**
- ❌ Graph has **infinite depth**
- ❌ Target is **close to start**
- ❌ **Level-order** traversal needed

---

## 🎨 Visualization Features

### What Makes This Implementation Special

1. **Three Learning Levels**
   - Minimal → Console → Animated
   - Progressive complexity
   - Multiple learning styles

2. **Professional Visuals**
   - Dark theme aesthetics
   - Color-coded states
   - Clear legends
   - Smooth animations

3. **Educational Focus**
   - Well-commented code
   - Step-by-step traces
   - Multiple examples

---

## 🔗 Related Algorithms

- **[Breadth-First Search (BFS)](Breadth-First-Search)** - Queue-based alternative
- **Depth-Limited Search (DLS)** - DFS with depth limit
- **Iterative Deepening DFS (IDDFS)** - Combines DFS & BFS benefits

---

## 📚 Further Reading

### Books
- **Russell & Norvig** - *AI: A Modern Approach* (Chapter 3. 4)
- **Cormen et al.** - *Introduction to Algorithms* (Chapter 22. 3)

### Online Resources
- [NetworkX Documentation](https://networkx.org/)
- [Matplotlib Animation](https://matplotlib.org/stable/api/animation_api.html)

### Related Wiki Pages
- [Installation & Setup](Installation-and-Setup)
- [Visualization Techniques](Visualization-Techniques)
- [Customization Guide](Customization-Guide)

---

<div align="center">

**Navigation:** [Home](Home) | [Next:  BFS →](Breadth-First-Search)

</div>