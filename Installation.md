
# 📦 Installation

Follow these steps to install Story Development Toolkit on your system.

---

## 📋 Requirements

| Requirement | Version |
|-------------|---------|
| Python | **3.11 or higher** (3.8+ for v1.x) |
| pip | Latest version |
| Git | Optional (for cloning) |

> **Note:** v2.0.0+ requires Python 3.11+. If you need Python 3.8-3.10, please use v1.0.0:
> ```bash
> pip install story-toolkit==1.0.0
> ```

---

## 🔧 Method 1: Install from PyPI (Recommended)

### Basic Installation (v1.0.0 compatible)

```bash
pip install story-toolkit
```

### With LLM Support (v2.0.0)

```bash
# OpenAI support (GPT-4, GPT-3.5)
pip install story-toolkit[openai]

# Anthropic support (Claude)
pip install story-toolkit[anthropic]

# Local LLM support (Ollama, llama.cpp - free)
pip install story-toolkit[local]

# All LLM backends
pip install story-toolkit[llm]
```

### With Export Support (v2.2.0)

```bash
# PDF and EPUB export
pip install story-toolkit[export]
```

### Complete Installation (v2.2.2)

```bash
# Everything: LLM + Export + all features
pip install story-toolkit[all]
```

### Verify Installation

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()
print(f"✅ Story Toolkit v{toolkit.__version__} installed!")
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

## 🤖 LLM Backend Setup (Optional - v2.0.0)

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
# Install Ollama from https://ollama.ai/

# Pull a model (choose one)
ollama pull llama2      # ~3.8 GB
ollama pull mistral     # ~4.1 GB
ollama pull phi         # ~1.6 GB (lightweight)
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

### Core Dependencies (v1.0.0+)

| Package | Version | Purpose |
|---------|---------|---------|
| `nltk` | >=3.8.1 | Natural Language Processing |
| `spacy` | >=3.7.0 | Advanced NLP capabilities |
| `textblob` | >=0.17.1 | Text processing |
| `pydantic` | >=2.5.0 | Data validation |
| `pyyaml` | >=6.0 | YAML file support |

### Optional Dependencies by Version

| Version | Feature | Package | Installation |
|---------|---------|---------|--------------|
| v2.0.0 | OpenAI | `openai>=1.0.0` | `[openai]` |
| v2.0.0 | Anthropic | `anthropic>=0.18.0` | `[anthropic]` |
| v2.0.0 | Local LLM | `ollama>=0.1.0` | `[local]` |
| v2.2.0 | PDF Export | `reportlab>=4.0` | `[export]` |
| v2.2.0 | EPUB Export | `ebooklib>=0.18` | `[export]` |

All core dependencies are automatically installed with `pip install story-toolkit`.

---

## ✅ Verifying the Installation

### Quick Test (v1.0.0 - v2.2.2)

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()
print(f"✅ Version: {toolkit.__version__}")
```

### Run Built-in Tests

```bash
# Run all tests
pytest tests/ -v

# Core tests (v1.0.0)
python -m tests.test_core

# Generator tests (v1.0.0)
python -m tests.test_generators

# LLM tests (v2.0.0)
python tests/test_llm_quick/test_quick_verify.py

# Memory tests (v2.1.0)
python tests/v2_1/test_memory.py

# Exporter tests (v2.2.0)
python tests/v2_2/test_exporters.py

# Template tests (v2.2.1)
python tests/v2_2_1/test_templates.py

# CLI tests (v2.2.2)
python tests/v2_2_2/test_cli.py
```

**Expected Output:**
```
✅ All core tests passed!
✅ LLM layer tests passed!
✅ Memory tests passed!
✅ Exporter tests passed!
✅ Template tests passed!
✅ CLI tests passed!
```

---

## 🚀 Quick Test After Installation

Create a file `test_install.py`:

```python
from story_toolkit import StoryToolkit

# Create toolkit instance
toolkit = StoryToolkit()

# Create a simple story (v1.0.0)
story = toolkit.create_story(genre="adventure", theme="discovery")

# Add a character (v1.0.0)
hero = toolkit.add_character_to_story(story, "Test Hero", "protagonist")
hero.add_trait("brave")

# Generate dialogue (v1.0.0)
dialogue = toolkit.dialogue_gen.generate_dialogue("Test Hero", "Villain", context="conflict")

print(f"✅ Story created: {story['metadata']['genre']}")
print(f"✅ Hero created: {hero.name}")
print(f"✅ Dialogue: {dialogue[0]}")
print("✅ Installation successful!")

# Optional: Test new features (v2.2.2)
print("\n🎉 New features available:")
print("   - LLM: pip install story-toolkit[openai]")
print("   - Memory: toolkit = StoryToolkit(memory_backend='sqlite')")
print("   - Templates: story = toolkit.use_template('hero_journey')")
print("   - CLI: story-toolkit story new --genre fantasy --theme courage")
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

# v2.0.0+ requires 3.11+
# If below 3.11, install v1.0.0 instead:
pip install story-toolkit==1.0.0
```

### Issue: OpenAI/Anthropic import error

```bash
# Install the specific backend
pip install story-toolkit[openai]    # For OpenAI
pip install story-toolkit[anthropic]  # For Anthropic
pip install story-toolkit[local]      # For local models
```

### Issue: reportlab or ebooklib not found

```bash
# Install export dependencies
pip install story-toolkit[export]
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

## 🔄 Upgrading Guide

### From v1.0.0 to v2.2.2

**No breaking changes!** All your v1.0.0 code will continue to work.

```bash
# Upgrade to latest version
pip install --upgrade story-toolkit

# Verify version
pip show story-toolkit
```

### To use new features (optional):

```python
# v2.0.0 - Add LLM for enhanced capabilities
from story_toolkit.llm import LLMFactory, LLMProvider
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm)

# v2.1.0 - Enable memory
toolkit = StoryToolkit(memory_backend="sqlite", db_path="stories.db")

# v2.2.1 - Use templates
story = toolkit.use_template("hero_journey")

# v2.2.2 - Use CLI
# $ story-toolkit story new --genre fantasy --theme courage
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
2. Check out [LLM Integration](LLM-Integration) for AI features (v2.0.0)
3. Learn about [Memory Guide](Memory-Guide) (v2.1.0)
4. Explore [Export Guide](Export-Guide) (v2.2.0)
5. Try [Templates Guide](Templates-Guide) (v2.2.1)
6. Use [CLI Guide](CLI-Guide) (v2.2.2)
7. Browse the [API Reference](API-Reference)
8. See [Examples](Examples) for code samples

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [LLM Integration](LLM-Integration) (v2.0.0)
- [Memory Guide](Memory-Guide) (v2.1.0)
- [Export Guide](Export-Guide) (v2.2.0)
- [Templates Guide](Templates-Guide) (v2.2.1)
- [CLI Guide](CLI-Guide) (v2.2.2)
- [API Reference](API-Reference)
- [FAQ](FAQ)
- [GitHub Repository](https://github.com/miladrezanezhad/story-toolkit)

---

*Having trouble? Open an [Issue](https://github.com/miladrezanezhad/story-toolkit/issues) on GitHub.*
