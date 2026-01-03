# 🆘 Troubleshooting

<div align="center">

**Common issues and their solutions**

![Help](https://img.shields.io/badge/Need_Help%3F-We're_Here-blue? style=for-the-badge)

</div>

---

## 🐛 Installation Issues

### Issue: `pip` command not found

**Error:**
```
bash: pip: command not found
```

**Solutions:**

**Option 1:** Try `pip3`
```bash
pip3 install matplotlib numpy
```

**Option 2:** Use Python module
```bash
python -m pip install matplotlib numpy
# or
python3 -m pip install matplotlib numpy
```

**Option 3:** Reinstall pip
```bash
# macOS/Linux
python3 -m ensurepip --upgrade

# Windows
python -m ensurepip --upgrade
```

---

### Issue: Permission Denied

**Error:**
```
ERROR: Could not install packages due to an EnvironmentError:  [Errno 13] Permission denied
```

**Solutions:**

**Option 1:** Use `--user` flag (recommended)
```bash
pip install --user matplotlib numpy
```

**Option 2:** Use virtual environment (best practice)
```bash
python3 -m venv venv
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

pip install matplotlib numpy
```

**Option 3:** Use sudo (not recommended)
```bash
sudo pip install matplotlib numpy
```

---

### Issue: `ModuleNotFoundError:  No module named 'matplotlib'`

**Error:**
```python
ModuleNotFoundError: No module named 'matplotlib'
```

**Solutions:**

**1.  Verify installation:**
```bash
pip list | grep matplotlib
# or
pip show matplotlib
```

**2. Check Python version:**
```bash
# Which Python are you using?
which python
which python3

# Check version
python --version
```

**3. Reinstall:**
```bash
pip uninstall matplotlib
pip install matplotlib
```

**4. Ensure correct environment:**
```bash
# If using venv, make sure it's activated
source venv/bin/activate  # You should see (venv) in prompt
```

---

## 🖼️ Visualization Issues

### Issue: Matplotlib window doesn't appear

**Error:** Script runs but no window shows up

**Solutions:**

**For macOS:**
```python
# Add at the top of your script
import matplotlib
matplotlib.use('TkAgg')
import matplotlib.pyplot as plt
```

**For Linux:**
```bash
# Install tkinter
sudo apt-get install python3-tk  # Ubuntu/Debian
sudo yum install python3-tkinter  # CentOS/RHEL
```

**For all platforms:**
```python
# Try different backend
import matplotlib
matplotlib.use('Qt5Agg')  # or 'TkAgg', 'GTK3Agg'
import matplotlib.pyplot as plt
```

**Force display:**
```python
# At the end of your script
plt. show(block=True)
```

---

### Issue: Animation doesn't play

**Error:** Window opens but graph is static

**Solutions:**

**1. Check FuncAnimation usage:**
```python
from matplotlib.animation import FuncAnimation

# Make sure you're calling plt.show()
anim = FuncAnimation(fig, update, frames=10, interval=1000)
plt.show()  # This is required!
```

**2. Try manual animation:**
```python
import matplotlib.pyplot as plt
plt.ion()  # Turn on interactive mode

for step in range(10):
    plt.clf()
    # ... draw your frame ...
    plt.draw()
    plt.pause(1)  # Pause for 1 second

plt.ioff()
plt.show()
```

**3. Check backend:**
```python
import matplotlib
print(matplotlib.get_backend())  # Should be interactive backend
```

---

### Issue: Graphs look cluttered/messy

**Symptoms:** Overlapping nodes, crossed edges, poor layout

**Solutions:**

**1. Use force-directed layout:**
```python
use_force_directed_layout = True
```

**2. Increase iterations:**
```python
pos = force_directed_positions(graph, iterations=500)
```

**3. Reduce graph density:**
```python
edge_prob = 0.15  # Lower probability
```

**4. Increase figure size:**
```python
fig, ax = plt.subplots(figsize=(16, 12))  # Larger
```

**5. Try different random seed:**
```python
layout_seed = 99  # Try different values
```

---

## 🔢 Algorithm Issues

### Issue: RecursionError (DFS)

**Error:**
```
RecursionError: maximum recursion depth exceeded
```

**Cause:** Graph too deep for recursive DFS

**Solutions:**

**1. Increase recursion limit:**
```python
import sys
sys.setrecursionlimit(10000)  # Default is ~1000
```

**2. Use iterative DFS instead:**
```python
def dfs_iterative(graph, start):
    stack = [start]
    visited = set()
    
    while stack: 
        node = stack.pop()
        if node not in visited:
            visited.add(node)
            print(f"Visiting: {node}")
            stack.extend(reversed(graph[node]))
    
    return visited
```

---

### Issue: KeyError in graph

**Error:**
```
KeyError: 5
```

**Cause:** Node referenced but not defined in graph

**Solutions:**

**1.  Ensure all nodes are in graph dictionary:**
```python
# Bad
graph = {
    0: [1, 2],
    1: [3]  # Node 2 and 3 missing! 
}

# Good
graph = {
    0: [1, 2],
    1: [3],
    2: [],      # Include even if no neighbors
    3: []
}
```

**2. Add validation:**
```python
def validate_graph(graph):
    all_nodes = set(graph.keys())
    for node, neighbors in graph.items():
        for neighbor in neighbors:
            if neighbor not in all_nodes:
                print(f"Warning: {neighbor} referenced but not in graph")
                return False
    return True

# Use it
if validate_graph(graph):
    run_algorithm()
```

---

### Issue: Infinite loop

**Symptoms:** Program never finishes

**Common Causes:**

**1. Cycle without visited set:**
```python
# Bad - will loop forever on cycles
def dfs_bad(graph, node):
    print(node)
    for neighbor in graph[node]:
        dfs_bad(graph, neighbor)  # No visited check! 

# Good - tracks visited
def dfs_good(graph, node, visited=None):
    if visited is None:
        visited = set()
    
    if node in visited:  # Prevent revisiting
        return
    
    visited.add(node)
    print(node)
    
    for neighbor in graph[node]: 
        dfs_good(graph, neighbor, visited)
```

**2. Add timeout for debugging:**
```python
import signal

def timeout_handler(signum, frame):
    raise TimeoutError("Algorithm took too long!")

signal.signal(signal. SIGALRM, timeout_handler)
signal.alarm(10)  # 10 second timeout

try:
    run_algorithm()
except TimeoutError: 
    print("Timeout - possible infinite loop")
finally:
    signal.alarm(0)  # Cancel alarm
```

---

## 🎨 Performance Issues

### Issue: Animation is too slow

**Symptoms:** Laggy, stuttering animation

**Solutions:**

**1. Reduce graph size:**
```python
num_nodes = 20  # Instead of 100
```

**2. Speed up animation:**
```python
animation_speed = 500  # Faster (lower = faster)
```

**3. Use simpler layout:**
```python
use_force_directed_layout = False  # Circular is faster
```

**4. Reduce layout iterations:**
```python
pos = force_directed_positions(graph, iterations=100)  # Instead of 250
```

**5.  Simplify visuals:**
```python
node_size = 300      # Smaller nodes
edge_width = 0.5     # Thinner edges
# Remove labels
```

---

### Issue: Out of memory

**Error:**
```
MemoryError
```

**Solutions:**

**1. Reduce graph size:**
```python
num_nodes = 50  # Instead of 500
```

**2. Don't store all frames:**
```python
# Instead of storing, compute on-the-fly
def update(frame):
    # Compute current state for this frame
    state = compute_state(frame)
    draw(state)
```

**3. Use generators:**
```python
def bfs_generator(graph, start):
    visited = set()
    queue = deque([start])
    
    while queue:
        node = queue.popleft()
        if node not in visited:
            visited.add(node)
            yield node, list(queue), visited. copy()
            queue.extend(graph[node])

# Use it
for state in bfs_generator(graph, start):
    draw(state)
```

---

## 📁 File/Path Issues

### Issue: File not found

**Error:**
```
FileNotFoundError: [Errno 2] No such file or directory:  'main.py'
```

**Solutions:**

**1. Check current directory:**
```bash
pwd  # Print working directory
ls   # List files
```

**2. Navigate to correct directory:**
```bash
cd "BREADTH FIRST SEARCH/Python code"
python bfs.py
```

**3. Use absolute paths:**
```bash
python "/full/path/to/Exploring-Uninformed-Search-Methods/BREADTH FIRST SEARCH/Python code/bfs.py"
```

---

### Issue: Can't save output

**Error:**
```
PermissionError: [Errno 13] Permission denied:  'output.gif'
```

**Solutions:**

**1. Check write permissions:**
```bash
ls -l  # Check permissions
chmod +w output.gif  # Add write permission
```

**2. Save to different location:**
```python
import os
output_dir = os.path.expanduser("~/Desktop")
plt.savefig(os.path.join(output_dir, "output.png"))
```

**3. Close file if open:**
```python
plt.close('all')  # Close all figures
plt.savefig('output.png')
```

---

## 🐍 Python Version Issues

### Issue:  Syntax errors on older Python

**Error:**
```
SyntaxError: invalid syntax
```

**Cause:** Using Python 2 or very old Python 3

**Solutions:**

**1. Check version:**
```bash
python --version
# Should be Python 3.7 or higher
```

**2. Use correct Python:**
```bash
python3 bfs.py  # Instead of python
```

**3. Update Python:**
```bash
# macOS
brew install python3

# Ubuntu/Debian
sudo apt-get update
sudo apt-get install python3. 9

# Windows
# Download from python.org
```

---

## 🔧 Library Compatibility Issues

### Issue: NumPy installation fails

**Error:**
```
ERROR: Could not build wheels for numpy
```

**Solutions:**

**1. Update pip:**
```bash
pip install --upgrade pip setuptools wheel
```

**2. Install pre-built binary:**
```bash
pip install numpy --only-binary : all:
```

**3. Use conda (alternative):**
```bash
conda install numpy
```

---

### Issue:  Matplotlib backend issues

**Error:**
```
ImportError: Cannot load backend 'TkAgg'
```

**Solutions:**

**1. Try different backend:**
```python
import matplotlib
matplotlib.use('Agg')  # Non-interactive
# or
matplotlib.use('Qt5Agg')
```

**2. Install backend dependencies:**
```bash
# Ubuntu/Debian
sudo apt-get install python3-tk

# macOS
brew install python-tk
```

---

## 📝 Common Logic Errors

### Issue: BFS/DFS returns wrong order

**Problem:** Algorithm visiting nodes in unexpected order

**Solutions:**

**1. Check graph structure:**
```python
print(graph)  # Verify connections
```

**2. Check neighbor order:**
```python
# If order matters, sort neighbors
for neighbor in sorted(graph[node]):
    # ... 
```

**3. Debug with prints:**
```python
def bfs_debug(graph, start):
    queue = deque([start])
    visited = set([start])
    
    while queue:
        print(f"Queue: {list(queue)}")
        node = queue.popleft()
        print(f"Visiting: {node}")
        
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```

---

### Issue: Nodes not updating in animation

**Problem:** Colors stay the same

**Solutions:**

**1. Ensure state is updating:**
```python
def update(frame):
    # Make sure these change each frame
    current_node = algorithm_states[frame]['current']
    visited = algorithm_states[frame]['visited']
    frontier = algorithm_states[frame]['frontier']
    
    print(f"Frame {frame}: Current={current_node}")  # Debug
    # ... 
```

**2. Clear axis each frame:**
```python
def update(frame):
    ax.clear()  # This is important!
    # ...  redraw everything ... 
```

---

## 🆘 Still Stuck? 

### Debugging Checklist

- [ ] Check Python version (`python --version`)
- [ ] Verify packages installed (`pip list`)
- [ ] Activate virtual environment if using one
- [ ] Check current directory (`pwd` or `cd`)
- [ ] Read error message carefully
- [ ] Add print statements to debug
- [ ] Try minimal example first
- [ ] Check file permissions
- [ ] Restart Python/terminal
- [ ] Check internet connection (for installations)

---

### Getting Help

**1. Check existing resources:**
- [ ] This troubleshooting page
- [ ] [Installation Guide](Installation-and-Setup)
- [ ] [Customization Guide](Customization-Guide)
- [ ] README. md in repository

**2. Search for error message:**
- Google the exact error
- Check [Stack Overflow](https://stackoverflow.com/)
- Look for similar issues on [GitHub](https://github.com/willow788/Exploring-Uninformed-Search-Methods/issues)

**3. Ask for help:**
- [Open an issue](https://github.com/willow788/Exploring-Uninformed-Search-Methods/issues/new) on GitHub
- Include:
  - Python version
  - Operating system
  - Full error message
  - Code that causes the problem
  - What you've already tried

---

## 📚 Useful Commands

### Diagnostic Commands

```bash
# Python version
python --version

# Installed packages
pip list

# Package details
pip show matplotlib

# Python path
which python

# Test import
python -c "import matplotlib; print(matplotlib.__version__)"

# Check backend
python -c "import matplotlib; print(matplotlib.get_backend())"
```

---

### Quick Fixes

```bash
# Reinstall everything
pip uninstall matplotlib numpy networkx
pip install matplotlib numpy networkx

# Clear Python cache
find . -type d -name __pycache__ -exec rm -r {} +
find . -type f -name '*.pyc' -delete

# Reset matplotlib config
rm -rf ~/.matplotlib
rm -rf ~/.cache/matplotlib
```

---

<div align="center">

**Navigation:** [← Customization](Customization-Guide) | [Home](Home) | [Next: Further Reading →](Further-Reading)

</div>