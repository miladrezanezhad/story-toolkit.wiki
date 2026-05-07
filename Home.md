# 📚 Story Development Toolkit Wiki

Welcome to the official documentation of **Story Development Toolkit**!

A comprehensive Python toolkit for generating engaging and coherent stories. Build characters, plots, dialogues, worlds, and check story coherence — all in one package. **NEW in v2.0.0:** Optional LLM support for advanced dialogue generation!

---

## 🚀 Quick Navigation

| Page | Description |
|------|-------------|
| [Installation](Installation) | How to install the toolkit (with optional LLM backends) |
| [Getting Started](Getting-Started) | Build your first story in 5 minutes |
| [API Reference](API-Reference) | Complete reference for all classes and methods |
| [LLM Integration](LLM-Integration) | **NEW** Guide for using OpenAI, Anthropic, and local models |
| [Examples](Examples) | Code examples for common use cases |
| [FAQ](FAQ) | Frequently asked questions |

---

## ✨ What Can You Do?

| Feature | Description |
|---------|-------------|
| 🎭 **Character Creation** | Build complex characters with traits, goals, skills, fears, and relationships |
| 📚 **Plot Generation** | Generate story structures for fantasy, mystery, romance, adventure, and sci-fi |
| 💬 **Dialogue Writing** | Create natural dialogues with context-aware templates — **NEW:** advanced AI-powered dialogues |
| 🌍 **World Building** | Design detailed fictional worlds with locations, cultures, rules, and factions |
| 🔍 **Coherence Checking** | Identify plot holes, character inconsistencies, and timeline issues |
| 📊 **Text Analysis** | Analyze readability, pacing, dialogue balance, and vocabulary richness |
| 🤖 **LLM Support** | **NEW in v2.0.0** — Optional integration with AI models |

---

## ⚡ Quick Example

### Basic Usage (v1 compatible)
```python
from story_toolkit import StoryToolkit

# Create toolkit instance
toolkit = StoryToolkit()

# Create a fantasy story
story = toolkit.create_story(genre="fantasy", theme="courage")

# Add a hero
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")
hero.add_goal("Save the kingdom")

# Generate dialogue
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Kai", "Villain", context="conflict"
)

for line in dialogue:
    print(line)
```

**Output:**
```
Kai: I can't believe you would do this!
Villain: You left me no choice.
Kai: There's always a choice. You just chose wrong.
```

### Advanced Usage with AI (NEW in v2.0.0)
```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Create LLM backend (Mock for testing, no API key)
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm)

# Generate advanced dialogue with AI
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Kai", "Villain",
    context="final_battle",
    use_advanced=True,   # Enable AI
    style="dramatic",    # natural, dramatic, poetic, humorous
    num_lines=8
)

for line in dialogue:
    print(line)

# Check LLM status
print(toolkit.get_llm_status())
```

---

## 📦 Installation

### Basic Installation (no LLM)
```bash
pip install story-toolkit
```

### With LLM Support (NEW in v2.0.0)
```bash
# OpenAI support (GPT-4, GPT-3.5)
pip install story-toolkit[openai]

# Anthropic support (Claude)
pip install story-toolkit[anthropic]

# Local LLM support (Ollama, free)
pip install story-toolkit[local]

# All backends
pip install story-toolkit[all]
```

### From Source
```bash
git clone https://github.com/miladrezanezhad/story-toolkit.git
cd story-toolkit
pip install -e .
```

---

## 🤖 LLM Backends (NEW in v2.0.0)

| Provider | Installation | API Key Required | Description |
|----------|--------------|------------------|-------------|
| **Mock** | Included | ❌ No | For testing without API |
| **OpenAI** | `pip install story-toolkit[openai]` | ✅ Yes | GPT-4, GPT-3.5 |
| **Anthropic** | `pip install story-toolkit[anthropic]` | ✅ Yes | Claude models |
| **Local** | `pip install story-toolkit[local]` | ❌ No | Ollama, llama.cpp (free) |

---

## 🔗 Useful Links

| Link | Description |
|------|-------------|
| [GitHub Repository](https://github.com/miladrezanezhad/story-toolkit) | Source code and releases |
| [English Documentation](https://miladrezanezhad.github.io/story-toolkit/eng/) | Full docs in English |
| [Persian Documentation](https://miladrezanezhad.github.io/story-toolkit/fa-ir/) | مستندات فارسی |
| [PyPI Package](https://pypi.org/project/story-toolkit/) | Python package index |
| [Issues](https://github.com/miladrezanezhad/story-toolkit/issues) | Report bugs or suggest features |
| [Discussions](https://github.com/miladrezanezhad/story-toolkit/discussions) | Community discussions |

---

## 📊 Project Stats

| Metric | Value |
|--------|-------|
| Version | **2.0.0** |
| License | MIT |
| Python | **3.11+** |
| Tests | 16+ (100% pass) |
| LLM Backends | 4 (Mock, OpenAI, Anthropic, Local) |
| Documentation | English & Persian |
| Release Date | May 8, 2026 |

---

## 🔄 Upgrading from v1.0.0

**No breaking changes!** All v1.0.0 code works unchanged.

To use new LLM features:
```python
# Optional: Add LLM for enhanced capabilities
from story_toolkit.llm import LLMFactory, LLMProvider

llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm)
```

---

## 👤 Author

**Milad Rezanezhad**

- GitHub: [@miladrezanezhad](https://github.com/miladrezanezhad)
- Project: [story-toolkit](https://github.com/miladrezanezhad/story-toolkit)

---

## 🌟 Support

If you find this project useful, please consider:

- ⭐ Starring the repository on GitHub
- 🐛 Reporting bugs via [Issues](https://github.com/miladrezanezhad/story-toolkit/issues)
- 💡 Suggesting features
- 📝 Improving documentation
