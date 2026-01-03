# 🎨 Visualization Techniques

<div align="center">

**Creating beautiful algorithm animations with Matplotlib**

![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=python&logoColor=white)

</div>

---

## 📖 Overview

This page explains the visualization techniques used in this repository to create stunning, educational animations of search algorithms.

---

## 🎭 Color Coding System

### Node States

Color-coding is essential for understanding algorithm progress:

| Color | State | Meaning |
|-------|-------|---------|
| 🟡 **Yellow/Amber** | Current | Node being processed right now |
| 🟢 **Green** | Visited | Node already explored |
| 🔵 **Cyan/Blue** | Frontier | Nodes in queue/stack (next to visit) |
| ⚪ **Light Gray** | Unvisited | Nodes not yet reached |

### Implementation Example

```python
def get_node_colors(visited, frontier, current):
    colors = []
    for node in graph:
        if node == current:
            colors.append('#FFA500')  # Amber/Orange
        elif node in visited: 
            colors.append('#2ECC71')  # Green
        elif node in frontier:
            colors.append('#3498DB')  # Blue
        else:
            colors.append('#95A5A6')  # Gray
    return colors
```

---

## 📊 Graph Layout Strategies

### 1️⃣ Circular Layout (Simple)

**Best for:** Small graphs, demonstrations

```python
import numpy as np

def circular_layout(nodes, radius=1):
    pos = {}
    n = len(nodes)
    for i, node in enumerate(nodes):
        angle = 2 * np.pi * i / n
        pos[node] = (radius * np.cos(angle), 
                     radius * np.sin(angle))
    return pos
```

**Pros:**
- ✅ Simple to implement
- ✅ Predictable positioning
- ✅ Works for any graph

**Cons:**
- ❌ Can have edge crossings
- ❌ Doesn't reflect graph structure

---

### 2️⃣ Force-Directed Layout (Advanced)

**Best for:** Clear visualization, professional output

Based on **Fruchterman-Reingold** algorithm:

```python
def force_directed_layout(graph, iterations=250):
    # Initialize positions randomly in a circle
    pos = circular_layout(graph. keys())
    
    for iteration in range(iterations):
        # Repulsive forces (all pairs)
        for node_a in graph:
            for node_b in graph:
                if node_a != node_b:
                    apply_repulsion(pos, node_a, node_b)
        
        # Attractive forces (edges only)
        for node in graph:
            for neighbor in graph[node]:
                apply_attraction(pos, node, neighbor)
        
        # Cool down over time
        temperature = 1.0 - (iteration / iterations)
    
    return pos
```

**Pros:**
- ✅ Reflects graph structure
- ✅ Minimizes edge crossings
- ✅ Aesthetically pleasing

**Cons:**
- ❌ More complex
- ❌ Computationally intensive
- ❌ Non-deterministic (without seed)

See [Force-Directed Layouts](Force-Directed-Layouts) for details.

---

### 3️⃣ NetworkX Layouts (When Using NetworkX)

```python
import networkx as nx

# Spring layout (force-directed)
pos = nx.spring_layout(G, seed=42)

# Circular layout
pos = nx.circular_layout(G)

# Kamada-Kawai layout
pos = nx.kamada_kawai_layout(G)

# Hierarchical layout (for trees)
pos = nx.nx_agraph.graphviz_layout(G, prog='dot')
```

---

## 🎬 Animation Techniques

### Method 1: FuncAnimation (Recommended)

```python
from matplotlib.animation import FuncAnimation

fig, ax = plt.subplots(figsize=(12, 8))

def update(frame):
    ax.clear()
    
    # Get current algorithm state
    visited, frontier, current = bfs_step(frame)
    
    # Draw graph with updated colors
    colors = get_node_colors(visited, frontier, current)
    draw_graph(ax, pos, colors)
    
    # Add title with current state
    ax.set_title(f"BFS Step {frame}:  Visiting Node {current}")

# Create animation
anim = FuncAnimation(fig, update, frames=num_steps, 
                     interval=1000, repeat=False)

plt.show()
```

**Parameters:**
- `frames`: Number of animation steps
- `interval`: Milliseconds between frames
- `repeat`: Loop animation? 

---

### Method 2: Manual Frame-by-Frame

```python
import matplotlib.pyplot as plt
import time

plt.ion()  # Interactive mode on

for step in algorithm_steps:
    plt.clf()  # Clear figure
    
    # Draw current state
    draw_graph(...)
    
    plt.draw()
    plt.pause(0.5)  # Pause for 0.5 seconds

plt.ioff()  # Interactive mode off
plt.show()  # Final display
```

**Use when:** Simple animations, debugging

---

## 🖌️ Styling Best Practices

### Dark Theme (Professional Look)

```python
# Set dark background
fig, ax = plt.subplots(facecolor='#1e1e1e', figsize=(12, 8))
ax.set_facecolor('#2d2d2d')

# Remove axes
ax.axis('off')

# Use light colors for elements
node_color = '#3498DB'
edge_color = '#7F8C8D'
text_color = '#ECF0F1'
```

---

### Light Theme (Paper/Presentation)

```python
# Set light background
fig, ax = plt. subplots(facecolor='white', figsize=(12, 8))

# Keep axes or remove
ax.axis('off')

# Use dark colors for contrast
node_color = '#2C3E50'
edge_color = '#95A5A6'
text_color = '#2C3E50'
```

---

### Font and Text Styling

```python
import matplotlib.pyplot as plt

# Set global font
plt.rcParams['font.family'] = 'sans-serif'
plt.rcParams['font.size'] = 12

# Title styling
ax.set_title("Breadth-First Search", 
             fontsize=20, 
             fontweight='bold',
             color='white')

# Node labels with shadows
for node, (x, y) in pos.items():
    ax.text(x, y, str(node),
            fontsize=14,
            ha='center',
            va='center',
            color='white',
            path_effects=[pe.withStroke(linewidth=3, 
                                        foreground='black')])
```

---

## 📐 Drawing Graph Elements

### Nodes

```python
# As scatter plot
ax.scatter(x_coords, y_coords,
           s=1000,              # Size
           c=colors,            # Colors
           edgecolors='white',  # Border
           linewidths=2,        # Border width
           zorder=2)            # Layer order
```

**Or as circles:**

```python
from matplotlib.patches import Circle

for node, (x, y) in pos.items():
    circle = Circle((x, y), radius=0.3,
                    color=node_colors[node],
                    ec='white', linewidth=2,
                    zorder=2)
    ax.add_patch(circle)
```

---

### Edges

```python
for node, neighbors in graph.items():
    x1, y1 = pos[node]
    for neighbor in neighbors:
        x2, y2 = pos[neighbor]
        
        # Draw line
        ax.plot([x1, x2], [y1, y2],
                color='#7F8C8D',
                linewidth=1.5,
                alpha=0.6,
                zorder=1)  # Behind nodes
```

**Directed edges (with arrows):**

```python
from matplotlib.patches import FancyArrowPatch

arrow = FancyArrowPatch((x1, y1), (x2, y2),
                        arrowstyle='->',
                        color='#7F8C8D',
                        linewidth=1.5,
                        mutation_scale=20,
                        zorder=1)
ax.add_patch(arrow)
```

---

### Labels

```python
# Node labels
for node, (x, y) in pos.items():
    ax.text(x, y, str(node),
            fontsize=12,
            ha='center',
            va='center',
            color='white',
            weight='bold')

# Edge labels (weights)
mid_x = (x1 + x2) / 2
mid_y = (y1 + y2) / 2
ax.text(mid_x, mid_y, "5",  # weight
        fontsize=10,
        bbox=dict(boxstyle='round', 
                  facecolor='white', 
                  alpha=0.8))
```

---

## 🎯 Legend and Annotations

### Adding a Legend

```python
from matplotlib.patches import Patch

legend_elements = [
    Patch(facecolor='#FFA500', label='Current'),
    Patch(facecolor='#2ECC71', label='Visited'),
    Patch(facecolor='#3498DB', label='Frontier'),
    Patch(facecolor='#95A5A6', label='Unvisited')
]

ax.legend(handles=legend_elements,
          loc='upper right',
          fontsize=12,
          framealpha=0.9)
```

---

### Status Text

```python
# Show queue/stack state
queue_text = f"Queue: {list(queue)}"
ax.text(0.5, 0.95, queue_text,
        transform=ax.transAxes,  # Use figure coordinates
        ha='center',
        fontsize=12,
        bbox=dict(boxstyle='round',
                  facecolor='wheat',
                  alpha=0.8))
```

---

## 📹 Saving Animations

### Save as GIF

```python
from matplotlib.animation import PillowWriter

anim = FuncAnimation(fig, update, frames=steps, interval=500)

writer = PillowWriter(fps=2)
anim.save('bfs_animation.gif', writer=writer)
```

---

### Save as MP4 (Better Quality)

```python
from matplotlib.animation import FFMpegWriter

writer = FFMpegWriter(fps=2, bitrate=1800)
anim.save('bfs_animation. mp4', writer=writer)
```

**Note:** Requires `ffmpeg` installed on your system.

---

### Save Individual Frames

```python
import os

os.makedirs('frames', exist_ok=True)

for i, step in enumerate(algorithm_steps):
    plt.clf()
    draw_step(step)
    plt.savefig(f'frames/frame_{i:03d}.png', 
                dpi=150, 
                bbox_inches='tight')
```

---

## 🎨 Advanced Techniques

### Highlighting Paths

```python
# Highlight the path being explored
path = [0, 1, 4, 5]

for i in range(len(path) - 1):
    x1, y1 = pos[path[i]]
    x2, y2 = pos[path[i+1]]
    
    ax.plot([x1, x2], [y1, y2],
            color='#E74C3C',  # Red
            linewidth=4,
            alpha=0.8,
            zorder=3)
```

---

### Fading Effects

```python
# Fade old visited nodes
for node in old_visited:
    alpha = 0.3  # Semi-transparent
    circle = Circle(pos[node], radius=0.3,
                    color='#2ECC71',
                    alpha=alpha)
    ax.add_patch(circle)
```

---

### Progress Bar

```python
from matplotlib.patches import Rectangle

# Draw progress bar
total_nodes = len(graph)
visited_count = len(visited)
progress = visited_count / total_nodes

# Background
ax.add_patch(Rectangle((0.1, 0.05), 0.8, 0.03,
                        transform=ax.transAxes,
                        facecolor='gray',
                        alpha=0.3))

# Progress
ax.add_patch(Rectangle((0.1, 0.05), 0.8 * progress, 0.03,
                        transform=ax.transAxes,
                        facecolor='#2ECC71'))
```

---

## 🔧 Performance Optimization

### For Large Graphs

```python
# Use collections for efficiency
from matplotlib.collections import LineCollection

# Create all edges at once
segments = []
for node, neighbors in graph.items():
    for neighbor in neighbors:
        segments.append([pos[node], pos[neighbor]])

lc = LineCollection(segments, 
                    colors='#7F8C8D',
                    linewidths=1,
                    alpha=0.6)
ax.add_collection(lc)
```

---

### Reduce Frame Count

```python
# Only animate key steps
key_frames = [0, 5, 10, 15, 20]  # Not every step

anim = FuncAnimation(fig, update, frames=key_frames, ...)
```

---

## 📚 Further Resources

### Related Wiki Pages
- [Force-Directed Layouts](Force-Directed-Layouts) - Physics-based positioning
- [Customization Guide](Customization-Guide) - Tweaking parameters
- [BFS Implementation](Breadth-First-Search) - See it in action

### External Resources
- [Matplotlib Animation Tutorial](https://matplotlib.org/stable/api/animation_api.html)
- [NetworkX Drawing](https://networkx.org/documentation/stable/reference/drawing.html)
- [Color Schemes](https://colorbrewer2.org/)

---

<div align="center">

**Navigation:** [← BFS](Breadth-First-Search) | [Home](Home) | [Next: Force-Directed →](Force-Directed-Layouts)

</div>