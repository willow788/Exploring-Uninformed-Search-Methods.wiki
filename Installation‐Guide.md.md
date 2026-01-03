# 🛠️ Installation & Setup

<div align="center">

**Get up and running in minutes**

![Python](https://img.shields.io/badge/Python-3.7+-blue? style=for-the-badge)

</div>

---

## 📋 Prerequisites

### System Requirements

- **Python:** 3.7 or higher
- **Operating System:** Windows, macOS, or Linux
- **RAM:** 2GB minimum (4GB recommended)
- **Disk Space:** ~100MB for dependencies

### Check Your Python Version

```bash
python --version
# or
python3 --version
```

Expected output: `Python 3.7.x` or higher

---

## 📦 Installation Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/willow788/Exploring-Uninformed-Search-Methods.git
cd Exploring-Uninformed-Search-Methods
```

**Or download ZIP:**
1. Visit the [repository](https://github.com/willow788/Exploring-Uninformed-Search-Methods)
2. Click **Code → Download ZIP**
3. Extract to your desired location

---

### Step 2: Set Up Virtual Environment (Recommended)

**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**On macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

You should see `(venv)` in your terminal prompt.

---

### Step 3: Install Dependencies

#### For DFS Implementations

**Minimal Version (No dependencies):**
```bash
# No installation needed! 
cd "DEPTH FIRST SEARCH/minimal Python code"
python main.py
```

**With Matplotlib Visualization:**
```bash
pip install matplotlib networkx
```

#### For BFS Implementation

```bash
pip install matplotlib numpy
```

**Full Installation (All Features):**
```bash
pip install matplotlib numpy networkx
```

---

## ✅ Verify Installation

### Test Minimal DFS

```bash
cd "DEPTH FIRST SEARCH/minimal Python code"
python main.py
```

**Expected Output:**
```
Visiting:  A
Visiting: B
Visiting: D
... 
```

---

### Test BFS with Visualization

```bash
cd "BREADTH FIRST SEARCH/Python code"
python bfs.py
```

**Expected Result:**
- A matplotlib window opens
- Animated graph traversal plays
- Colors change as BFS progresses

---

## 🐛 Troubleshooting Installation

### Issue: `pip:  command not found`

**Solution:**
```bash
# Try pip3 instead
pip3 install matplotlib numpy

# Or use python -m pip
python -m pip install matplotlib numpy
```

---

### Issue: Permission Denied (macOS/Linux)

**Solution:**
```bash
# Use --user flag
pip install --user matplotlib numpy

# Or use sudo (not recommended)
sudo pip install matplotlib numpy
```

---

### Issue: `ModuleNotFoundError:  No module named 'matplotlib'`

**Solution:**
```bash
# Ensure you're in the virtual environment
# Check installation
pip list | grep matplotlib

# Reinstall if needed
pip install --upgrade matplotlib
```

---

### Issue:  Matplotlib Window Not Opening

**Solution for macOS:**
```python
# Add this at the top of the script
import matplotlib
matplotlib.use('TkAgg')
import matplotlib.pyplot as plt
```

**Solution for Linux:**
```bash
# Install tkinter
sudo apt-get install python3-tk  # Ubuntu/Debian
sudo yum install python3-tkinter  # CentOS/RHEL
```

---

### Issue: NumPy Installation Fails

**Solution:**
```bash
# Update pip first
pip install --upgrade pip

# Install with pre-built wheels
pip install numpy --only-binary : all: 

# Or install from conda (if using Anaconda)
conda install numpy
```

---

## 🎨 IDE Setup (Optional)

### Visual Studio Code

1. **Install Python Extension**
   - Open VS Code
   - Go to Extensions (Ctrl+Shift+X)
   - Search "Python"
   - Install Microsoft's Python extension

2. **Select Interpreter**
   - Press Ctrl+Shift+P
   - Type "Python: Select Interpreter"
   - Choose your virtual environment

3. **Run Files**
   - Open any `.py` file
   - Press F5 or click Run button

---

### PyCharm

1. **Open Project**
   - File → Open
   - Select repository folder

2. **Configure Interpreter**
   - File → Settings → Project → Python Interpreter
   - Add → Virtual Environment → Existing
   - Select `venv/bin/python`

3. **Install Packages**
   - PyCharm will detect missing packages
   - Click "Install requirements"

---

### Jupyter Notebook (For Experiments)

```bash
pip install jupyter

# Start Jupyter
jupyter notebook

# Create a new notebook
# Copy and paste code from the repository
```

---

## 📁 Directory Structure After Setup

```
Exploring-Uninformed-Search-Methods/
├── venv/                           # Virtual environment
├── DEPTH FIRST SEARCH/
│   ├── minimal Python code/
│   │   └── main.py                ✅ Ready to run
│   ├── DFS with Visuals/
│   │   └── Python code/
│   │       └── main.py            ✅ Ready to run
│   └── DFS using Matplotlib/
│       └── Python code/
│           └── main.py            ✅ Ready to run
├── BREADTH FIRST SEARCH/
│   └── Python code/
│       └── bfs.py                 ✅ Ready to run
└── README.md
```

---

## 🚀 Quick Start Commands

### Run Everything

```bash
# Activate virtual environment first! 

# DFS - Minimal
cd "DEPTH FIRST SEARCH/minimal Python code"
python main.py

# DFS - Visual
cd "../DFS with Visuals/Python code"
python main.py

# DFS - Matplotlib
cd "../../DFS using Matplotlib/Python code"
python main.py

# BFS - Animated
cd "../../../BREADTH FIRST SEARCH/Python code"
python bfs.py
```

---

## 🔧 Advanced Configuration

### Using Conda Instead of Pip

```bash
# Create conda environment
conda create -n searchalgo python=3.9
conda activate searchalgo

# Install packages
conda install matplotlib numpy networkx
```

---

### Using Poetry (Modern Dependency Management)

```bash
# Install Poetry
curl -sSL https://install.python-poetry.org | python3 -

# Initialize (if not already done)
poetry init

# Install dependencies
poetry add matplotlib numpy networkx

# Run scripts
poetry run python bfs.py
```

---

## 📚 Dependency Details

| Package | Version | Purpose |
|---------|---------|---------|
| **Python** | 3.7+ | Core language |
| **matplotlib** | Latest | Visualization & animation |
| **numpy** | Latest | Numerical computations (BFS layout) |
| **networkx** | Latest | Graph operations (DFS visual) |

### Minimal vs Full Setup

**Minimal (No visualization):**
- Just Python 3.7+
- Run: `minimal Python code` examples

**Standard (BFS + some DFS):**
```bash
pip install matplotlib numpy
```

**Full (Everything):**
```bash
pip install matplotlib numpy networkx
```

---

## 🎯 Next Steps

After successful installation: 

1. ✅ **Test Basic DFS** - Run minimal implementation
2. 📊 **Explore Visualizations** - Try animated versions
3. 🎛️ **Customize Parameters** - See [Customization Guide](Customization-Guide)
4. 🌊 **Try BFS** - Explore the new implementation
5. 📖 **Read Algorithm Guides** - Understand the theory

---

## 🆘 Still Having Issues?

- 📖 Check the [Troubleshooting](Troubleshooting) page
- 🐛 Open an [Issue on GitHub](https://github.com/willow788/Exploring-Uninformed-Search-Methods/issues)
- 📧 Contact the author

---

<div align="center">

**Navigation:** [← Home](Home) | [Next: DFS Guide →](Depth-First-Search)

</div>