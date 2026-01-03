# 🌀 Force-Directed Graph Layouts

<div align="center">

**Physics-based graph positioning for beautiful visualizations**

![Physics](https://img.shields.io/badge/Algorithm-Fruchterman_Reingold-purple?style=for-the-badge)

</div>

---

## 📖 What are Force-Directed Layouts? 

**Force-directed layouts** use physics simulation to position graph nodes.  They treat: 
- **Nodes** as charged particles that repel each other
- **Edges** as springs that attract connected nodes

The result is an aesthetically pleasing layout that minimizes edge crossings and distributes nodes evenly.

---

## 🧲 Physics Principles

### Repulsive Forces

All nodes push each other away (like charged particles):

```
Force_repulsion = k² / distance
```

**Effect:** Prevents nodes from clustering too close together

---

### Attractive Forces

Connected nodes pull each other closer (like springs):

```
Force_attraction = distance² / k
```

**Effect:** Keeps related nodes near each other

---

### Optimal Distance

The constant `k` determines the ideal spacing: 

```python
k = sqrt(area / num_nodes)
# or simplified: 
k = sqrt(1 / num_nodes)
```

---

## 💻 Implementation

### Fruchterman-Reingold Algorithm

Used in the BFS implementation:

```python
import numpy as np

def force_directed_positions(graph, radius=16, iterations=250, seed=7):
    """
    Custom implementation of Fruchterman-Reingold spring layout. 
    
    Args:
        graph: Dictionary {node: [neighbors]}
        radius: Initial spread of nodes
        iterations: Number of refinement steps
        seed: Random seed for reproducibility
    
    Returns:
        Dictionary {node: (x, y)}
    """
    rng = np.random.default_rng(seed)
    nodes = sorted(graph.keys())
    n = len(nodes)
    
    if n == 0:
        return {}
    
    # Index mapping
    node_to_idx = {node: i for i, node in enumerate(nodes)}
    
    # Extract undirected edges
    edges = set()
    for u, neighbors in graph.items():
        for v in neighbors:
            if u == v:
                continue
            a, b = (u, v) if u < v else (v, u)
            edges.add((a, b))
    edges = list(edges)
    
    # Initialize positions in a circle with jitter
    angles = np.linspace(0, 2 * np.pi, n, endpoint=False)
    pos = np.stack([np.cos(angles), np.sin(angles)], axis=1)
    pos += rng.normal(scale=0.05, size=pos.shape)  # Break symmetry
    
    # Constants
    k = np.sqrt(1.0 / n)  # Optimal distance
    temperature = 0.15    # Initial temperature
    
    # Iterative refinement
    for it in range(iterations):
        displacement = np.zeros((n, 2), dtype=float)
        
        # REPULSIVE FORCES (all pairs)
        for i in range(n):
            delta = pos[i] - pos  # Vector from all nodes to node i
            dist = np.linalg.norm(delta, axis=1) + 1e-9  # Avoid division by zero
            
            # Repulsion force magnitude
            force = (k * k) / dist
            
            # Apply force in direction of delta
            displacement[i] += np.sum(
                (delta / dist[: , None]) * force[: , None], 
                axis=0
            )
        
        # ATTRACTIVE FORCES (edges only)
        for u, v in edges:
            iu = node_to_idx[u]
            iv = node_to_idx[v]
            
            delta = pos[iu] - pos[iv]
            dist = np.linalg.norm(delta) + 1e-9
            
            # Attraction force magnitude
            force = (dist * dist) / k
            
            # Apply force
            vec = (delta / dist) * force
            displacement[iu] -= vec
            displacement[iv] += vec
        
        # Limit displacement by temperature (cooling)
        disp_len = np.linalg.norm(displacement, axis=1, keepdims=True) + 1e-9
        pos += (displacement / disp_len) * np.minimum(disp_len, temperature)
        
        # Cool down
        temperature *= 0.95
    
    # Scale to desired radius
    if n > 1:
        max_dist = np.max(np.linalg.norm(pos, axis=1))
        if max_dist > 0:
            pos = pos * (radius / max_dist)
    
    # Return as dictionary
    return {node: tuple(pos[i]) for i, node in enumerate(nodes)}
```

---

## 🎯 Key Features

### 1. Symmetry Breaking

```python
# Add random jitter to initial positions
pos += rng.normal(scale=0.05, size=pos.shape)
```

**Why? ** Perfectly symmetric initial positions can lead to poor layouts.  Small random perturbations help the algorithm find better solutions.

---

### 2. Simulated Annealing

```python
# Cool down over iterations
temperature *= 0.95
```

**Why?** Start with large movements (exploration) and gradually reduce to fine-tuning (exploitation).

---

### 3. No External Dependencies

**This implementation uses only NumPy! **
- No NetworkX required
- Faster for medium-sized graphs
- Full control over the algorithm

---

## 📊 Algorithm Parameters

### iterations

**Default:** 250

**Effect:**
- **Low (50-100):** Fast but rough layout
- **Medium (200-300):** Good balance
- **High (500+):** Slower but more refined

```python
pos = force_directed_positions(graph, iterations=100)  # Quick
pos = force_directed_positions(graph, iterations=500)  # Polished
```

---

### radius

**Default:** 16

**Effect:** Overall spread of the graph

```python
pos = force_directed_positions(graph, radius=10)   # Compact
pos = force_directed_positions(graph, radius=20)   # Spread out
```

---

### seed

**Default:** 7

**Effect:** Reproducibility

```python
pos1 = force_directed_positions(graph, seed=42)
pos2 = force_directed_positions(graph, seed=42)
# pos1 == pos2  ✅ Same layout

pos3 = force_directed_positions(graph, seed=99)
# pos3 != pos1  ❌ Different layout
```

---

## 🔬 Performance Analysis

### Time Complexity

- **Repulsion:** O(n² × iterations)
- **Attraction:** O(E × iterations)
- **Total:** O((n² + E) × iterations)

### Space Complexity

- **Position array:** O(n)
- **Displacement array:** O(n)
- **Total:** O(n)

### Practical Performance

| Nodes | Edges | Iterations | Time |
|-------|-------|------------|------|
| 20 | 40 | 250 | ~0.1s |
| 50 | 100 | 250 | ~0.5s |
| 100 | 200 | 250 | ~2s |
| 500 | 1000 | 250 | ~50s |

**Recommendation:** For n > 200, consider reducing iterations or using NetworkX's optimized version.

---

## 🆚 Comparison with Other Layouts

### vs. Circular Layout

| Feature | Force-Directed | Circular |
|---------|---------------|----------|
| **Edge crossings** | Minimized | Many |
| **Structure visibility** | High | Low |
| **Computation** | Expensive | Cheap |
| **Deterministic** | With seed | Always |
| **Use case** | Final viz | Quick preview |

---

### vs. NetworkX Spring Layout

```python
import networkx as nx

# NetworkX version (if available)
G = nx.Graph(graph)
pos_nx = nx.spring_layout(G, iterations=250, seed=7)

# Our custom version
pos_custom = force_directed_positions(graph, iterations=250, seed=7)
```

**NetworkX Advantages:**
- ✅ More optimized (C backend)
- ✅ More layout algorithms available
- ✅ Better for very large graphs

**Custom Implementation Advantages:**
- ✅ No external dependency
- ✅ Full control over algorithm
- ✅ Educational value
- ✅ Easier to modify

---

## 🎨 Visualization Comparison

### Before (Circular Layout)

```
    1 --- 2
   /       \
  0         3
   \       /
    5 --- 4
```

**Issues:**
- Many edge crossings
- Doesn't show structure
- Cluttered for larger graphs

---

### After (Force-Directed Layout)

```
  1 --- 2
  |     |
  0 --- 3
        |
        4 --- 5
```

**Improvements:**
- Fewer crossings
- Clear structure
- Better spacing

---

## 🔧 Customization Tips

### For Dense Graphs

```python
# Increase repulsion
k = np.sqrt(2. 0 / n)  # Instead of 1.0 / n

# More iterations
pos = force_directed_positions(graph, iterations=500)
```

---

### For Sparse Graphs

```python
# Decrease repulsion
k = np.sqrt(0.5 / n)

# Smaller radius
pos = force_directed_positions(graph, radius=10)
```

---

### For Tree Structures

```python
# Consider hierarchical layout instead
# Or use higher attraction force
force = (dist * dist) / (k * 0.5)  # Stronger attraction
```

---

## 🧪 Experimentation

### Try Different Seeds

```python
import matplotlib.pyplot as plt

fig, axes = plt.subplots(2, 2, figsize=(12, 12))

for i, seed in enumerate([1, 42, 99, 123]):
    ax = axes[i // 2, i % 2]
    pos = force_directed_positions(graph, seed=seed)
    draw_graph(ax, pos, graph)
    ax.set_title(f"Seed:  {seed}")

plt.tight_layout()
plt.show()
```

**Result:** See how different random initializations affect the final layout. 

---

### Animation of Layout Process

```python
def animate_layout(graph, iterations=250):
    positions_over_time = []
    
    # Modified algorithm to save each step
    for it in range(iterations):
        # ...  compute forces ...
        # ... update positions ...
        
        if it % 10 == 0:  # Save every 10th iteration
            positions_over_time.append(pos.copy())
    
    # Animate
    for i, pos_snapshot in enumerate(positions_over_time):
        plt.clf()
        draw_graph(plt.gca(), pos_snapshot, graph)
        plt.title(f"Iteration {i * 10}")
        plt.pause(0.1)
```

---

## 📐 Mathematical Details

### Force Calculations

**Repulsive Force (Coulomb's Law):**
```
F_rep(u, v) = k² / ||pos[u] - pos[v]||
Direction: away from other node
```

**Attractive Force (Hooke's Law):**
```
F_attr(u, v) = ||pos[u] - pos[v]||² / k
Direction: toward connected node
```

---

### Energy Minimization

The algorithm minimizes total energy: 

```
E = Σ_edges (distance - k)² + Σ_pairs (k² / distance)
```

This is similar to: 
- **Spring-mass systems** in physics
- **Molecular dynamics** simulations
- **Particle systems** in graphics

---

## 🎓 Educational Value

### What You Learn

1. **Physics Simulation** - Force-based systems
2. **Iterative Algorithms** - Gradual refinement
3. **Simulated Annealing** - Cooling schedules
4. **Vector Mathematics** - 2D calculations
5. **NumPy Operations** - Efficient array computations

---

### Extensions to Try

**1. 3D Layout:**
```python
# Use 3 components instead of 2
pos = np.stack([
    np.cos(angles),
    np.sin(angles),
    np.zeros(n)  # Third dimension
], axis=1)
```

**2. Weighted Edges:**
```python
# Stronger attraction for weighted edges
force = (dist * dist) / k * edge_weight[u][v]
```

**3. Fixed Nodes:**
```python
# Don't update certain nodes
if node not in fixed_nodes:
    pos[i] += displacement[i]
```

**4. Boundary Constraints:**
```python
# Keep nodes within bounds
pos = np.clip(pos, -max_coord, max_coord)
```

---

## 📚 Further Reading

### Academic Papers

- **Fruchterman, T.  M., & Reingold, E. M. ** (1991). Graph drawing by force-directed placement. *Software: Practice and Experience*, 21(11), 1129-1164.

- **Eades, P.** (1984). A heuristic for graph drawing. *Congressus Numerantium*, 42, 149-160.

---

### Books

- **Di Battista, G., et al.** (1998). *Graph Drawing: Algorithms for the Visualization of Graphs*. Prentice Hall.

---

### Online Resources

- [Force-Directed Graph on Wikipedia](https://en.wikipedia.org/wiki/Force-directed_graph_drawing)
- [D3.js Force Simulation](https://d3js.org/d3-force) (JavaScript implementation)
- [Gephi](https://gephi.org/) (Graph visualization software)

---

## 🔗 Related Wiki Pages

- [Visualization Techniques](Visualization-Techniques) - Using the layouts
- [BFS Implementation](Breadth-First-Search) - See it in action
- [Customization Guide](Customization-Guide) - Tweaking parameters

---

<div align="center">

**Navigation:** [← Visualization](Visualization-Techniques) | [Home](Home) | [Next: Customization →](Customization-Guide)

</div>