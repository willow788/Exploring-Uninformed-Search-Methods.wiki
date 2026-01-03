# 🎛️ Customization Guide

<div align="center">

**Tweaking parameters for different experiments**

![Customize](https://img.shields.io/badge/Customize-Your_Way-brightgreen?style=for-the-badge)

</div>

---

## 📖 Overview

This guide shows you how to customize the search algorithm implementations for different use cases, experiments, and visualizations.

---

## 🌊 BFS Customization

### Graph Configuration

**Location:** `BREADTH FIRST SEARCH/Python code/bfs. py`

```python
# Graph Configuration
num_nodes = 20              # Number of nodes in the graph
edge_prob = 0.2             # Probability of edge creation (0.0 to 1.0)
start_node = 0              # Starting node for BFS traversal
```

---

#### num_nodes

**Effect:** Size of the generated graph

**Examples:**

```python
# Small graph (quick animation)
num_nodes = 10

# Medium graph (balanced)
num_nodes = 20

# Large graph (complex structure)
num_nodes = 50

# Very large (slow but impressive)
num_nodes = 100
```

**Recommendations:**
- 🎓 Learning: 10-15 nodes
- 🎨 Presentations: 20-30 nodes
- 🔬 Experiments: 50+ nodes

---

#### edge_prob

**Effect:** Graph density (connectivity)

**Examples:**

```python
# Sparse graph (few connections)
edge_prob = 0.1

# Balanced graph
edge_prob = 0.2

# Dense graph (highly connected)
edge_prob = 0.5

# Very dense (almost complete)
edge_prob = 0.8
```

**Expected Edges:**
```
num_edges ≈ edge_prob × (num_nodes × (num_nodes - 1) / 2)

Examples:
- 20 nodes, 0.2 prob → ~38 edges
- 20 nodes, 0.5 prob → ~95 edges
```

**Recommendations:**
- Sparse trees: 0.05 - 0.15
- Typical graphs: 0.2 - 0.3
- Dense networks: 0.4 - 0.6

---

#### start_node

**Effect:** Which node to begin traversal from

```python
# Start from first node
start_node = 0

# Start from middle
start_node = num_nodes // 2

# Start from random node
import random
start_node = random. randint(0, num_nodes - 1)
```

---

### Animation Settings

```python
# Animation Settings
animation_speed = 1200      # Milliseconds per frame
```

#### animation_speed

**Effect:** Speed of the animation

```python
# Fast (for quick demos)
animation_speed = 500       # 0.5 seconds per frame

# Medium (balanced)
animation_speed = 1000      # 1 second per frame

# Slow (for detailed observation)
animation_speed = 2000      # 2 seconds per frame

# Very slow (educational)
animation_speed = 3000      # 3 seconds per frame
```

**Formula:**
```
Total animation time ≈ animation_speed × num_nodes (in ms)
```

---

### Layout Options

```python
# Layout Configuration
use_random_graph = True              # True: random, False: predefined
use_force_directed_layout = True     # True: spring, False: circular
layout_seed = 7                      # Seed for reproducibility
random_layout_radius = 16            # Spread of the graph
```

---

#### use_random_graph

**Effect:** Graph source

```python
# Use randomly generated graph
use_random_graph = True

# Use predefined test graph
use_random_graph = False
graph = {
    0: [1, 2],
    1: [0, 3, 4],
    2: [0, 5],
    3: [1],
    4: [1, 5],
    5: [2, 4]
}
```

**When to use predefined:**
- Testing specific structures
- Reproducible examples
- Known edge cases

---

#### use_force_directed_layout

**Effect:** Layout algorithm

```python
# Beautiful physics-based layout (recommended)
use_force_directed_layout = True

# Simple circular layout (faster)
use_force_directed_layout = False
```

**Comparison:**

| Layout | Speed | Quality | Best For |
|--------|-------|---------|----------|
| Force-Directed | Slower | High | Final visualizations |
| Circular | Fast | Basic | Quick tests |

---

#### layout_seed

**Effect:** Reproducibility of random elements

```python
# Same layout every time
layout_seed = 42

# Different layout each time
layout_seed = None  # or use random. randint(1, 1000)
```

---

#### random_layout_radius

**Effect:** Graph spread

```python
# Compact layout
random_layout_radius = 10

# Standard spread
random_layout_radius = 16

# Very spread out
random_layout_radius = 25
```

---

## 🌳 DFS Customization

### Minimal Implementation

**Location:** `DEPTH FIRST SEARCH/minimal Python code/main.py`

**Custom Graph:**

```python
# Edit the graph structure
graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': ['F'],
    'F': []
}

# Change starting node
dfs(graph, 'A')  # Start from 'A'
dfs(graph, 'C')  # Start from 'C'
```

---

### DFS with Visuals

**Location:** `DEPTH FIRST SEARCH/DFS with Visuals/Python code/main.py`

**Customize Output:**

```python
def dfs_visual(graph, node, visited=None, stack=None, depth=0):
    # Add depth tracking
    print(f"{'  ' * depth}Visiting:  {node} (depth {depth})")
    
    # ...  rest of algorithm ... 
    
    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs_visual(graph, neighbor, visited, stack, depth + 1)
```

---

### DFS with Matplotlib

**Location:** `DEPTH FIRST SEARCH/DFS using Matplotlib/Python code/main. py`

**Customize Colors:**

```python
# Change node colors
node_colors = {
    'current': '#FF0000',    # Red instead of amber
    'visited': '#00FF00',    # Bright green
    'frontier': '#0000FF',   # Bright blue
    'unvisited': '#CCCCCC'   # Light gray
}
```

**Customize Graph Style:**

```python
# Edit in the drawing function
nx.draw_networkx_nodes(G, pos,
                       node_size=800,        # Smaller nodes
                       node_color=colors,
                       edgecolors='black',   # Black borders
                       linewidths=3)         # Thicker borders

nx.draw_networkx_edges(G, pos,
                       width=2,              # Thicker edges
                       edge_color='blue',    # Blue edges
                       style='dashed')       # Dashed lines
```

---

## 🎨 Visual Customization

### Figure Size

```python
# Small (for screenshots)
fig, ax = plt.subplots(figsize=(8, 6))

# Standard
fig, ax = plt.subplots(figsize=(12, 8))

# Large (for presentations)
fig, ax = plt.subplots(figsize=(16, 12))

# Wide (for widescreen)
fig, ax = plt.subplots(figsize=(16, 9))
```

---

### Color Schemes

#### Professional Dark Theme

```python
# Background
fig. patch.set_facecolor('#1e1e1e')
ax.set_facecolor('#2d2d2d')

# Node colors
colors = {
    'current': '#FFA500',   # Amber
    'visited': '#2ECC71',   # Green
    'frontier': '#3498DB',  # Blue
    'unvisited': '#95A5A6'  # Gray
}

# Edge color
edge_color = '#7F8C8D'  # Dark gray

# Text color
text_color = '#ECF0F1'  # Almost white
```

---

#### Light Academic Theme

```python
# Background
fig.patch.set_facecolor('white')
ax.set_facecolor('white')

# Node colors (darker for contrast)
colors = {
    'current': '#E67E22',   # Orange
    'visited': '#27AE60',   # Dark green
    'frontier': '#2980B9',  # Dark blue
    'unvisited':  '#BDC3C7'  # Light gray
}

# Edge color
edge_color = '#34495E'  # Dark gray-blue

# Text color
text_color = '#2C3E50'  # Very dark gray
```

---

#### Colorblind-Friendly

```python
colors = {
    'current': '#E69F00',   # Orange
    'visited': '#009E73',   # Bluish green
    'frontier': '#0072B2',  # Blue
    'unvisited': '#999999'  # Gray
}
```

---

### Font Customization

```python
import matplotlib.pyplot as plt

# Global font settings
plt.rcParams['font.family'] = 'DejaVu Sans'
plt.rcParams['font.size'] = 12
plt.rcParams['font.weight'] = 'normal'

# Title font
ax.set_title("Breadth-First Search",
             fontsize=24,
             fontweight='bold',
             fontfamily='serif')

# Node label font
for node, (x, y) in pos.items():
    ax.text(x, y, str(node),
            fontsize=14,
            fontweight='bold',
            fontfamily='monospace')
```

---

### Node Sizes

```python
# Small nodes (for large graphs)
node_size = 500

# Medium nodes (standard)
node_size = 1000

# Large nodes (for small graphs)
node_size = 2000

# Variable sizes (by degree)
node_sizes = [len(graph[node]) * 300 for node in graph]
```

---

### Edge Styles

```python
# Solid lines
edge_style = 'solid'

# Dashed lines
edge_style = 'dashed'

# Dotted lines
edge_style = 'dotted'

# Mixed (conditional)
edge_styles = ['solid' if (u, v) in tree_edges else 'dashed'
               for u, v in edges]
```

---

## 🔧 Advanced Customization

### Custom Graph Structures

#### Binary Tree

```python
def create_binary_tree(depth):
    graph = {}
    nodes = range(2**depth - 1)
    
    for i in nodes:
        left = 2*i + 1
        right = 2*i + 2
        
        children = []
        if left < len(nodes):
            children.append(left)
        if right < len(nodes):
            children.append(right)
        
        graph[i] = children
    
    return graph

# Use it
graph = create_binary_tree(depth=4)  # 15 nodes
```

---

#### Grid Graph

```python
def create_grid_graph(rows, cols):
    graph = {}
    
    for r in range(rows):
        for c in range(cols):
            node = r * cols + c
            neighbors = []
            
            # Up, Down, Left, Right
            if r > 0:
                neighbors.append((r-1) * cols + c)
            if r < rows - 1:
                neighbors.append((r+1) * cols + c)
            if c > 0:
                neighbors.append(r * cols + (c-1))
            if c < cols - 1:
                neighbors.append(r * cols + (c+1))
            
            graph[node] = neighbors
    
    return graph

# Use it
graph = create_grid_graph(5, 5)  # 5×5 grid
```

---

#### Cycle Graph

```python
def create_cycle_graph(n):
    graph = {}
    for i in range(n):
        graph[i] = [(i-1) % n, (i+1) % n]
    return graph

# Use it
graph = create_cycle_graph(10)  # 10-node cycle
```

---

### Custom Layouts

#### Hierarchical Layout (for trees)

```python
def hierarchical_layout(graph, root=0, width=10, vert_gap=2):
    pos = {}
    
    def assign_positions(node, depth, left, right):
        pos[node] = ((left + right) / 2, -depth * vert_gap)
        
        children = graph[node]
        if children:
            child_width = (right - left) / len(children)
            for i, child in enumerate(children):
                child_left = left + i * child_width
                child_right = child_left + child_width
                assign_positions(child, depth + 1, 
                               child_left, child_right)
    
    assign_positions(root, 0, -width/2, width/2)
    return pos

# Use it
pos = hierarchical_layout(tree_graph)
```

---

#### Grid Layout

```python
def grid_layout(graph, cols):
    pos = {}
    for i, node in enumerate(sorted(graph.keys())):
        row = i // cols
        col = i % cols
        pos[node] = (col, -row)
    return pos

# Use it
pos = grid_layout(graph, cols=5)
```

---

### Animation Customization

#### Custom Frame Function

```python
def custom_update(frame):
    ax.clear()
    
    # Get current state
    visited, frontier, current = bfs_states[frame]
    
    # Custom visualization
    draw_custom_graph(ax, visited, frontier, current)
    
    # Add custom annotations
    ax.text(0.5, 0.95, f"Step {frame + 1}/{len(bfs_states)}",
            transform=ax.transAxes,
            ha='center',
            fontsize=16,
            bbox=dict(boxstyle='round', facecolor='yellow'))
    
    # Add statistics
    stats = f"Visited: {len(visited)} | Frontier: {len(frontier)}"
    ax.text(0.5, 0.05, stats,
            transform=ax.transAxes,
            ha='center',
            fontsize=12)

anim = FuncAnimation(fig, custom_update, 
                     frames=len(bfs_states),
                     interval=animation_speed)
```

---

#### Save High-Quality Output

```python
# High-resolution PNG
plt.savefig('bfs_visualization.png', 
            dpi=300, 
            bbox_inches='tight',
            facecolor=fig.get_facecolor())

# Vector format (PDF)
plt.savefig('bfs_visualization.pdf',
            bbox_inches='tight')

# High-quality GIF
from matplotlib.animation import PillowWriter
writer = PillowWriter(fps=2, bitrate=1800)
anim.save('bfs_animation. gif', writer=writer, dpi=150)
```

---

## 📊 Performance Tuning

### For Large Graphs (100+ nodes)

```python
# Reduce animation frames
num_frames = min(50, num_nodes)  # Cap at 50 frames

# Use simpler layout
use_force_directed_layout = False  # Circular is faster

# Reduce iterations for force layout
def force_directed_positions(graph, iterations=100):  # Instead of 250

# Simplify drawing
node_size = 300  # Smaller nodes
edge_width = 0.5  # Thinner edges
```

---

### For Smooth Animations

```python
# Optimal frame rate
animation_speed = 1000 / desired_fps  # e.g., 1000/30 for 30fps

# Reduce matplotlib overhead
plt.rcParams['animation. embed_limit'] = 2**20  # 1MB

# Use blitting (faster updates)
anim = FuncAnimation(fig, update, 
                     frames=num_frames,
                     interval=animation_speed,
                     blit=True)  # Enable blitting
```

---

## 💡 Example Configurations

### Configuration 1: Quick Demo

```python
# Small, fast, clear
num_nodes = 10
edge_prob = 0.3
animation_speed = 800
use_force_directed_layout = True
layout_seed = 42
```

---

### Configuration 2: Educational

```python
# Medium size, slow, detailed
num_nodes = 15
edge_prob = 0.25
animation_speed = 2000
use_force_directed_layout = True
# Add more annotations and explanations
```

---

### Configuration 3: Presentation

```python
# Professional look, smooth
num_nodes = 25
edge_prob = 0.2
animation_speed = 1200
use_force_directed_layout = True
# High-quality output
dpi = 300
figsize = (16, 12)
```

---

### Configuration 4: Stress Test

```python
# Large graph, performance testing
num_nodes = 100
edge_prob = 0.15
animation_speed = 500
use_force_directed_layout = False  # Too slow otherwise
# Simplified visualization
```

---

## 🎯 Quick Reference

### Common Parameters

| Parameter | Small Graph | Medium Graph | Large Graph |
|-----------|-------------|--------------|-------------|
| `num_nodes` | 10-15 | 20-30 | 50-100 |
| `edge_prob` | 0.2-0.4 | 0.2-0.3 | 0.1-0.2 |
| `animation_speed` | 1500-2000 | 1000-1500 | 500-1000 |
| `iterations` | 150-200 | 200-250 | 100-150 |

---

## 🔗 Related Pages

- [BFS Implementation](Breadth-First-Search) - See BFS in action
- [DFS Implementation](Depth-First-Search) - See DFS variants
- [Visualization Techniques](Visualization-Techniques) - Visual best practices
- [Force-Directed Layouts](Force-Directed-Layouts) - Layout algorithms

---

<div align="center">

**Navigation:** [← Force-Directed](Force-Directed-Layouts) | [Home](Home) | [Next:  Troubleshooting →](Troubleshooting)

</div>