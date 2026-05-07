
# 📦 Installation

Follow these steps to install Story Development Toolkit on your system.

---

## 📋 Requirements

| Requirement | Version |
|-------------|---------|
| Python | **3.11 or higher** (3.8+ for v1.x) |
| pip | Latest version |
| Git | Optional (for cloning) |

> **Note:** v2.0.0 requires Python 3.11+. If you need Python 3.8-3.10, please use v1.0.0.

---

## 🔧 Method 1: Install from PyPI (Recommended)

### Basic Installation (No LLM)

```bash
pip install story-toolkit
```

### With LLM Support (NEW in v2.0.0)

```bash
# OpenAI support (GPT-4, GPT-3.5)
pip install story-toolkit[openai]

# Anthropic support (Claude)
pip install story-toolkit[anthropic]

# Local LLM support (Ollama, llama.cpp - free)
pip install story-toolkit[local]

# All LLM backends
pip install story-toolkit[all]
```

### Verify Installation

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()
print("✅ Story Development Toolkit installed successfully!")
```

---

## 🐍 Method 2: Install from GitHub (Development)

### Step 1: Clone the Repository

```bash
git clone https://github.com/miladrezanezhad/story-toolkit.git
cd story-toolkit
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Optional - Install as Editable Package

```bash
pip install -e .
```

With this method, any changes you make to the source code will be reflected immediately.

---

## 🤖 LLM Backend Setup (Optional)

### OpenAI Setup

```python
import os
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Set your API key
os.environ["OPENAI_API_KEY"] = "sk-..."

# Create OpenAI backend
llm = LLMFactory.create_backend(
    provider=LLMProvider.OPENAI,
    model="gpt-3.5-turbo",
    temperature=0.8
)

toolkit = StoryToolkit(llm_backend=llm)
```

### Local LLM Setup (Ollama - Free)

```bash
# Install Ollama
# Visit https://ollama.ai/ for installation instructions

# Pull a model
ollama pull llama2
```

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Create local backend (no API key needed)
llm = LLMFactory.create_backend(
    provider=LLMProvider.LOCAL,
    model="llama2",
    temperature=0.7
)

toolkit = StoryToolkit(llm_backend=llm)
```

### Mock Backend for Testing (No API Required)

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Mock backend - perfect for testing
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm)
```

---

## 📚 Dependencies

### Core Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `nltk` | >=3.8.1 | Natural Language Processing |
| `spacy` | >=3.7.0 | Advanced NLP capabilities |
| `textblob` | >=0.17.1 | Text processing |
| `pydantic` | >=2.5.0 | Data validation |
| `pyyaml` | >=6.0 | YAML file support |

### Optional LLM Dependencies

| Package | For | Installation |
|---------|-----|--------------|
| `openai` | OpenAI GPT models | `pip install story-toolkit[openai]` |
| `anthropic` | Claude models | `pip install story-toolkit[anthropic]` |
| `ollama` | Local models (free) | `pip install story-toolkit[local]` |

All core dependencies are automatically installed with `pip install story-toolkit`.

---

## ✅ Verifying the Installation

### Quick Test

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()
print(f"✅ Version: {toolkit.__version__}")
```

### Run Built-in Tests

```bash
# Run all tests
pytest tests/ -v

# Run core tests
python -m tests.test_core

# Run generator tests
python -m tests.test_generators

# Run LLM tests (requires LLM backend)
python tests/test_llm_quick/test_quick_verify.py
```

**Expected Output:**

```
🧪 STORY TOOLKIT v2.0.0 - CORE TESTS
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

# Generate dialogue
dialogue = toolkit.dialogue_gen.generate_dialogue("Test Hero", "Villain", context="conflict")

print(f"✅ Story created: {story['metadata']['genre']}")
print(f"✅ Hero created: {hero.name}")
print(f"✅ Dialogue: {dialogue[0]}")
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
python -m pip install story-toolkit

# Linux/Mac
python3 -m pip install story-toolkit
```

### Issue: Permission denied

```bash
# Add --user flag
pip install --user story-toolkit
```

### Issue: Python version too old

```bash
# Check your Python version
python --version

# v2.0.0 requires 3.11+
# If below 3.11, install v1.0.0 instead:
pip install story-toolkit==1.0.0
```

### Issue: OpenAI/Anthropic import error

```bash
# Install the specific backend
pip install story-toolkit[openai]   # For OpenAI
pip install story-toolkit[anthropic] # For Anthropic
pip install story-toolkit[local]     # For local models
```

### Issue: Module not found

```bash
# Make sure you're in the correct environment
pip list | grep story-toolkit

# Reinstall if needed
pip uninstall story-toolkit -y
pip install story-toolkit
```

---

## 🔄 Upgrading from v1.0.0

```bash
# Upgrade to v2.0.0
pip install --upgrade story-toolkit

# Verify version
pip show story-toolkit
```

**No breaking changes!** All your v1.0.0 code will continue to work.

To use new LLM features:
```python
# Optional: Add LLM for enhanced capabilities
from story_toolkit.llm import LLMFactory, LLMProvider

llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm)
```

---

## 🗑️ Uninstalling

```bash
pip uninstall story-toolkit
```

---

## 📖 Next Steps

After installation:

1. Read the [Getting Started](Getting-Started) guide
2. Check out [LLM Integration](LLM-Integration) for AI features
3. Browse the [API Reference](API-Reference)
4. See [Examples](Examples) for code samples

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [LLM Integration](LLM-Integration) (NEW)
- [API Reference](API-Reference)
- [FAQ](FAQ)
- [GitHub Repository](https://github.com/miladrezanezhad/story-toolkit)

---

*Having trouble? Open an [Issue](https://github.com/miladrezanezhad/story-toolkit/issues) on GitHub.*
