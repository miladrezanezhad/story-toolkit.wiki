## 📄 **Wiki - Installation**


# 📦 Installation

Follow these steps to install Story Development Toolkit on your system.

---

## 📋 Requirements

| Requirement | Version |
|-------------|---------|
| Python | 3.8 or higher |
| pip | Latest version |
| Git | Optional (for cloning) |

---

## 🔧 Method 1: Install from GitHub (Recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/miladrezanezhad/story-toolkit.git
cd story-toolkit
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Verify Installation

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()
print("✅ Story Development Toolkit installed successfully!")
```

---

## 📦 Method 2: Install as Editable Package

```bash
git clone https://github.com/miladrezanezhad/story-toolkit.git
cd story-toolkit
pip install -e .
```

With this method, any changes you make to the source code will be reflected immediately.

---

## 🐍 Method 3: Install from PyPI (Coming Soon)

```bash
pip install story-toolkit
```

*Note: PyPI package is coming soon. For now, use Method 1 or 2.*

---

## 📚 Dependencies

The toolkit requires the following Python packages:

| Package | Version | Purpose |
|---------|---------|---------|
| `nltk` | >=3.8.1 | Natural Language Processing |
| `spacy` | >=3.7.0 | Advanced NLP capabilities |
| `textblob` | >=0.17.1 | Text processing |
| `pydantic` | >=2.5.0 | Data validation |
| `pyyaml` | >=6.0 | YAML file support |

All dependencies are automatically installed with `pip install -r requirements.txt`.

---

## ✅ Verifying the Installation

Run the built-in tests to ensure everything works:

```bash
# Run core tests
python -m tests.test_core

# Run generator tests
python -m tests.test_generators

# Run NLP tests
python -m tests.test_nlp
```

**Expected Output:**

```
🧪 STORY TOOLKIT - CORE TESTS
========================================
✅ StoryEngine tests passed!
✅ Character tests passed!
✅ Plot tests passed!
✅ WorldBuilder tests passed!
========================================
✅ All core tests passed!
```

---

## 🚀 Quick Test After Installation

Create a file `test_install.py`:

```python
from story_toolkit import StoryToolkit

# Create toolkit instance
toolkit = StoryToolkit()

# Create a simple story
story = toolkit.create_story(genre="adventure", theme="discovery")

# Add a character
hero = toolkit.add_character_to_story(story, "Test Hero", "protagonist")
hero.add_trait("brave")

# Print success
print(f"✅ Story created: {story['metadata']['genre']}")
print(f"✅ Hero created: {hero.name}")
print("✅ Installation successful!")
```

Run it:

```bash
python test_install.py
```

---

## 🐛 Troubleshooting

### Issue: `pip` not found

```bash
# Windows
python -m pip install -r requirements.txt

# Linux/Mac
python3 -m pip install -r requirements.txt
```

### Issue: Permission denied

```bash
# Add --user flag
pip install --user -r requirements.txt
```

### Issue: Python version too old

```bash
# Check your Python version
python --version

# If below 3.8, download from:
# https://www.python.org/downloads/
```

### Issue: spacy fails to build

```bash
# Install spacy separately
pip install spacy --no-build-isolation
```

### Issue: Module not found

```bash
# Make sure you're in the correct directory
cd story-toolkit
pip install -e .
```

---

## 🗑️ Uninstalling

```bash
# If installed as editable package
pip uninstall story-toolkit

# If installed from GitHub
# Just delete the folder
rm -rf story-toolkit  # Linux/Mac
# or manually delete the folder on Windows
```

---

## 📖 Next Steps

After installation:

1. Read the [Getting Started](Getting-Started) guide
2. Check out [Examples](Examples)
3. Browse the [API Reference](API-Reference)

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [API Reference](API-Reference)
- [FAQ](FAQ)
- [GitHub Repository](https://github.com/miladrezanezhad/story-toolkit)

---

*Having trouble? Open an [Issue](https://github.com/miladrezanezhad/story-toolkit/issues) on GitHub.*
