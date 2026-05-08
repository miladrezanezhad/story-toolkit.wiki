# 📚 Story Development Toolkit Wiki

Welcome to the official documentation of **Story Development Toolkit**!

A comprehensive Python toolkit for generating engaging and coherent stories. Build characters, plots, dialogues, worlds, and check story coherence — all in one package.

**🎉 Version 2.2.2** brings: SQLite Memory, PDF/EPUB/HTML Exporters, 5 Pre-built Templates, and CLI Tool!

---

## 🚀 Quick Navigation

| Page | Description |
|------|-------------|
| [Installation](Installation) | How to install the toolkit (with all optional features) |
| [Getting Started](Getting-Started) | Build your first story in 5 minutes |
| [API Reference](API-Reference) | Complete reference for all classes and methods (v1 → v2.2.2) |
| [LLM Integration](LLM-Integration) | Guide for using OpenAI, Anthropic, and local models |
| [Memory Guide](Memory-Guide) | Using SQLite database for story persistence |
| [Export Guide](Export-Guide) | Export stories to PDF, EPUB, HTML |
| [Templates Guide](Templates-Guide) | Using 5 pre-built story structures |
| [CLI Guide](CLI-Guide) | Command-line interface usage |
| [Examples](Examples) | Code examples for common use cases |
| [FAQ](FAQ) | Frequently asked questions |

---

## ✨ What Can You Do?

| Feature | Version | Description |
|---------|---------|-------------|
| 🎭 **Character Creation** | v1.0.0 | Build complex characters with traits, goals, skills, fears, relationships |
| 📚 **Plot Generation** | v1.0.0 | Generate story structures for multiple genres |
| 💬 **Dialogue Writing** | v1.0.0 | Create natural dialogues with context-aware templates |
| 🌍 **World Building** | v1.0.0 | Design detailed fictional worlds with locations, cultures, rules, factions |
| 🔍 **Coherence Checking** | v1.0.0 | Identify plot holes, character inconsistencies, timeline issues |
| 📊 **Text Analysis** | v1.0.0 | Analyze readability, pacing, dialogue balance, vocabulary richness |
| 🤖 **LLM Support** | v2.0.0 | Optional AI-powered dialogue generation |
| 💾 **Long-term Memory** | v2.1.0 | SQLite database for persistent story storage |
| 📄 **Export Formats** | v2.2.0 | PDF, EPUB, HTML (4 templates), Bionic Reading |
| 📋 **Pre-built Templates** | v2.2.1 | 5 ready-to-use story structures |
| 💻 **CLI Tool** | v2.2.2 | Command-line interface for easy usage |

---

## ⚡ Quick Example

### Basic Usage (v1.0.0 compatible)
```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()
story = toolkit.create_story(genre="fantasy", theme="courage")
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")
hero.add_goal("Save the kingdom")

dialogue = toolkit.dialogue_gen.generate_dialogue("Kai", "Villain", context="conflict")
for line in dialogue:
    print(line)
```

### Using Pre-built Templates (v2.2.1)
```python
story = toolkit.use_template("hero_journey", genre="fantasy", theme="redemption")
templates = toolkit.list_templates()
```

### Using Memory (v2.1.0)
```python
toolkit = StoryToolkit(memory_backend="sqlite", db_path="stories.db")
story = toolkit.create_story("fantasy", "courage", save_to_memory=True)
toolkit.add_event(1, "Hero finds map", "plot", 9)
timeline = toolkit.get_timeline()
```

### Export to PDF (v2.2.0)
```python
from story_toolkit.exporters import PDFExporter, ExportConfig, PDFStyle

config = ExportConfig(title="My Story", author="Me", pdf_style=PDFStyle.PRINT)
exporter = PDFExporter(config)
exporter.export(story, "my_story.pdf")
```

### CLI Usage (v2.2.2)
```bash
story-toolkit story new --genre fantasy --theme courage
story-toolkit template list
story-toolkit template use hero_journey
```

---

## 📦 Installation

### Basic Installation (v1.0.0)
```bash
pip install story-toolkit
```

### With Optional Features
```bash
# LLM Support (v2.0.0)
pip install story-toolkit[openai]      # OpenAI
pip install story-toolkit[anthropic]   # Anthropic
pip install story-toolkit[local]       # Local LLM

# Export Support (v2.2.0)
pip install story-toolkit[export]      # PDF, EPUB

# Everything (v2.2.2)
pip install story-toolkit[all]
```

### From Source
```bash
git clone https://github.com/miladrezanezhad/story-toolkit.git
cd story-toolkit
pip install -e .
```

---

## 📊 Version History

| Version | Features | Python |
|---------|----------|--------|
| **v2.2.2** | CLI Tool | 3.11+ |
| v2.2.1 | Pre-built Templates (5 structures) | 3.11+ |
| v2.2.0 | Exporters (PDF, EPUB, HTML, Bionic) | 3.11+ |
| v2.1.0 | Memory Layer (SQLite, Timeline) | 3.11+ |
| v2.0.0 | LLM Layer (OpenAI, Anthropic, Local) | 3.11+ |
| v1.0.0 | Core Features (Character, Plot, World) | 3.8+ |

---

## 🤖 LLM Backends (v2.0.0)

| Provider | Installation | API Key | Cost |
|----------|--------------|---------|------|
| **Mock** | Included | ❌ | Free (testing) |
| **OpenAI** | `[openai]` | ✅ | Paid |
| **Anthropic** | `[anthropic]` | ✅ | Paid |
| **Local (Ollama)** | `[local]` | ❌ | Free |

---

## 📋 Pre-built Templates (v2.2.1)

| Template | Genre | Stages | Description |
|----------|-------|--------|-------------|
| `hero_journey` | Fantasy/Adventure | 12 | Campbell's monomyth |
| `three_act` | General | 3 | Standard 3-act structure |
| `mystery_clues` | Mystery | 5 | Detective story structure |
| `romance_beat` | Romance | 15 | 15-beat romance structure |
| `horror_cycle` | Horror | 6 | Classic horror structure |

---

## 📄 Export Formats (v2.2.0)

| Format | Styles/Templates | Use Case |
|--------|------------------|----------|
| **PDF** | PRINT, MANUSCRIPT, EBOOK | Printing, Publishers, Screen |
| **EPUB** | Standard | eBook (Amazon, Kobo, Apple) |
| **HTML** | MODERN, CLASSIC, DARK, MINIMAL | Web pages |
| **Bionic** | Configurable strength | Faster reading |

---

## 💻 CLI Commands (v2.2.2)

```bash
# Story management
story-toolkit story new --genre fantasy --theme courage
story-toolkit story new --genre sci_fi --theme survival --complexity 5
story-toolkit story new --genre fantasy --theme courage --output story.json
story-toolkit story list

# Template management
story-toolkit template list
story-toolkit template use hero_journey
story-toolkit template use three_act --theme redemption
```

---

## 🔗 Useful Links

| Link | Description |
|------|-------------|
| [GitHub Repository](https://github.com/miladrezanezhad/story-toolkit) | Source code and releases |
| [English Documentation](https://miladrezanezhad.github.io/story-toolkit/eng/) | Full docs in English |
| [Persian Documentation](https://miladrezanezhad.github.io/story-toolkit/fa-ir/) | مستندات فارسی |
| [PyPI Package](https://pypi.org/project/story-toolkit/) | Python package index |
| [Issues](https://github.com/miladrezanezhad/story-toolkit/issues) | Report bugs |
| [Discussions](https://github.com/miladrezanezhad/story-toolkit/discussions) | Community discussions |

---

## 📊 Project Stats

| Metric | Value |
|--------|-------|
| Version | **2.2.2** |
| License | MIT |
| Python | 3.11+ |
| Tests | 30+ (100% pass) |
| LLM Backends | 4 |
| Export Formats | 4 |
| Story Templates | 5 |
| Documentation | English & Persian |
| Release Date | May 8, 2026 |

---

## 🔄 Upgrading from Older Versions

### From v1.0.0 to v2.x.x
**No breaking changes!** All v1.0.0 code works unchanged.

```python
# This v1.0.0 code still works perfectly in v2.2.2
from story_toolkit import StoryToolkit
toolkit = StoryToolkit()
story = toolkit.create_story("fantasy", "courage")
```

### To use new features (optional)
```python
# v2.0.0 - Add LLM
from story_toolkit.llm import LLMFactory, LLMProvider
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm)

# v2.1.0 - Add Memory
toolkit = StoryToolkit(memory_backend="sqlite")

# v2.2.1 - Use Templates
story = toolkit.use_template("hero_journey")

# v2.2.2 - Use CLI
# $ story-toolkit story new --genre fantasy --theme courage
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
