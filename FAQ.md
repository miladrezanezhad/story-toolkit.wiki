
# ❓ Frequently Asked Questions

Common questions and answers about Story Development Toolkit v2.2.2.

---

## 📋 General Questions

### What is Story Development Toolkit?

Story Development Toolkit is a comprehensive Python library that helps writers and developers generate engaging and coherent stories. It provides tools for character creation, plot generation, dialogue writing, world building, story coherence analysis, memory storage, export capabilities, templates, and CLI.

**Version features:**
- **v1.0.0**: Core features
- **v2.0.0**: LLM integration for advanced dialogue
- **v2.1.0**: SQLite memory storage
- **v2.2.0**: Export to PDF, EPUB, HTML
- **v2.2.1**: 5 pre-built story templates
- **v2.2.2**: CLI tool

### Is it free to use?

Yes! Story Development Toolkit is completely free and open-source under the MIT License. You can use it for personal, educational, or commercial projects.

### What Python version do I need?

**v2.0.0+ requires Python 3.11 or higher.** If you need Python 3.8-3.10, please use v1.0.0:

```bash
pip install story-toolkit==1.0.0
```

### Does it require an API key or internet connection?

**No for basic features.** Everything runs locally. The optional LLM features (v2.0.0) require API keys for OpenAI/Anthropic, but local LLM (Ollama) works completely offline and free!

### Can I use it for commercial projects?

Absolutely! The MIT License allows commercial use.

---

## 🤖 LLM & AI Features (v2.0.0)

### What is LLM support?

LLM (Large Language Model) support allows you to use AI models like OpenAI's GPT-4, Anthropic's Claude, or local models like Llama 2 for generating more natural, creative, and context-aware dialogues.

### Do I need an API key?

| Backend | API Key Required | Cost |
|---------|------------------|------|
| **Mock** | ❌ No | Free (testing) |
| **OpenAI** | ✅ Yes | Paid |
| **Anthropic** | ✅ Yes | Paid |
| **Local (Ollama)** | ❌ No | **Free!** |

### How do I use LLM features?

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm)

dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Hero", "Villain",
    use_advanced=True,
    style="dramatic",
    num_lines=8
)
```

### What dialogue styles are available?

| Style | Description |
|-------|-------------|
| `natural` | Everyday conversation |
| `dramatic` | Intense, emotional scenes |
| `poetic` | Beautiful, lyrical language |
| `humorous` | Funny, witty exchanges |

### Can I use local free LLMs?

Yes! With Ollama:

```bash
ollama pull llama2
```

```python
llm = LLMFactory.create_backend(
    provider=LLMProvider.LOCAL,
    model="llama2"
)
```

### Is v1.0.0 code compatible with v2.x.x?

**Yes! 100% backward compatible.** All v1.0.0 code works unchanged in v2.2.2.

---

## 💾 Memory Features (v2.1.0)

### What is SQLite memory?

SQLite memory allows you to permanently save stories to a database file. Stories persist even after closing Python.

### How do I use memory?

```python
toolkit = StoryToolkit(memory_backend="sqlite", db_path="stories.db")
story = toolkit.create_story("fantasy", "courage", save_to_memory=True)

# Add events to timeline
toolkit.add_event(1, "Hero finds map", "plot", 9)

# View timeline
for event in toolkit.get_timeline():
    print(f"Chapter {event.chapter}: {event.description}")

# List all saved stories
for s in toolkit.list_stored_stories():
    print(s.name)
```

---

## 📄 Export Features (v2.2.0)

### What formats can I export to?

| Format | Use Case |
|--------|----------|
| **PDF** | Print books, publishers, screen reading |
| **EPUB** | eBooks (Amazon, Kobo, Apple Books) |
| **HTML** | Web pages (4 templates) |
| **JSON** | Raw data |
| **Markdown** | Readable text |

### How do I export to PDF?

```python
from story_toolkit.exporters import PDFExporter, ExportConfig, PDFStyle

config = ExportConfig(title="My Story", author="Me", pdf_style=PDFStyle.PRINT)
exporter = PDFExporter(config)
exporter.export(story, "my_story.pdf")
```

### What PDF styles are available?

| Style | Use Case |
|-------|----------|
| `PRINT` | Standard print books |
| `MANUSCRIPT` | Publisher submission |
| `EBOOK` | Screen reading |

---

## 📋 Templates (v2.2.1)

### What templates are available?

| Template | Stages | Genre |
|----------|--------|-------|
| `hero_journey` | 12 | Fantasy/Adventure |
| `three_act` | 3 | General |
| `mystery_clues` | 5 | Mystery |
| `romance_beat` | 15 | Romance |
| `horror_cycle` | 6 | Horror |

### How do I use templates?

```python
story = toolkit.use_template("hero_journey", genre="fantasy", theme="redemption")
templates = toolkit.list_templates()
```

---

## 💻 CLI Tool (v2.2.2)

### What CLI commands are available?

```bash
# Story management
story-toolkit story new --genre fantasy --theme courage
story-toolkit story list

# Template management
story-toolkit template list
story-toolkit template use hero_journey
```

### How do I install the CLI?

```bash
pip install story-toolkit
```

The `story-toolkit` command is automatically added to your PATH.

---

## 🔧 Installation & Setup

### How do I install with all features?

```bash
pip install story-toolkit[all]
```

### How do I install specific features?

```bash
pip install story-toolkit[openai]      # OpenAI only
pip install story-toolkit[anthropic]   # Anthropic only
pip install story-toolkit[local]       # Local LLM only
pip install story-toolkit[export]      # PDF/EPUB export only
```

### How do I upgrade from v1.0.0?

```bash
pip install --upgrade story-toolkit
```

No code changes needed! Your existing code continues to work.

### Does it work on Windows/Mac/Linux?

Yes! It works on all major operating systems.

---

## 🐛 Troubleshooting

### The coherence score is 0%. Is that normal?

The coherence checker finds issues in sample data. A low score means it detected problems — use the recommendations to improve your story.

### Why are LLM dialogues not working?

1. Check LLM status: `print(toolkit.get_llm_status())`
2. For OpenAI/Anthropic, verify API key
3. For local LLM, ensure Ollama is running: `ollama list`

### Why can't I find `story-toolkit` command?

Reinstall with: `pip install --upgrade story-toolkit`

Or run with: `python -m story_toolkit.cli.main --help`

### "No module named story_toolkit.llm"

Update to latest version: `pip install --upgrade story-toolkit`

---

## 🔄 Upgrading Guide

### From v1.0.0 to v2.2.2

**No breaking changes!** All v1.0.0 code works unchanged.

```python
# This v1.0.0 code still works in v2.2.2
from story_toolkit import StoryToolkit
toolkit = StoryToolkit()
story = toolkit.create_story("fantasy", "courage")
```

### To use new features (optional):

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

## 📖 Documentation

### Where can I find full documentation?

- 📖 [API Reference](API-Reference) — Complete API docs
- 🚀 [Getting Started](Getting-Started) — Quick start
- 💡 [Examples](Examples) — Code examples
- 🤖 [LLM Integration](LLM-Integration) — AI features
- 💾 [Memory Guide](Memory-Guide) — SQLite storage
- 📄 [Export Guide](Export-Guide) — PDF, EPUB, HTML
- 📋 [Templates Guide](Templates-Guide) — Story structures
- 💻 [CLI Guide](CLI-Guide) — Command line
- 🇬🇧 [English Docs](https://miladrezanezhad.github.io/story-toolkit/eng/)
- 🇮🇷 [مستندات فارسی](https://miladrezanezhad.github.io/story-toolkit/fa-ir/)

### Is there documentation in other languages?

Yes! Full documentation is available in English and Persian (فارسی).

---

## 🔮 Future Plans

### What's coming next?

- **v2.3.0 planned:**
  - More LLM backends (Google Gemini, Cohere)
  - Batch story generation
  - Story templates gallery

- **v3.0.0 planned:**
  - Vector database for semantic search
  - Web-based editor
  - Real-time collaboration

### Will it remain free?

Yes! The project is and will remain free and open-source under MIT License.

---

## 📧 Contact

### How can I reach the author?

- GitHub: [@miladrezanezhad](https://github.com/miladrezanezhad)
- Project: [story-toolkit](https://github.com/miladrezanezhad/story-toolkit)

---

## 🔗 Related Pages

- [Installation](Installation)
- [Getting Started](Getting-Started)
- [LLM Integration](LLM-Integration)
- [Memory Guide](Memory-Guide)
- [Export Guide](Export-Guide)
- [Templates Guide](Templates-Guide)
- [CLI Guide](CLI-Guide)
- [API Reference](API-Reference)
- [Examples](Examples)
- [Home](Home)

---

*Didn't find your answer? Open an [Issue](https://github.com/miladrezanezhad/story-toolkit/issues) or start a [Discussion](https://github.com/miladrezanezhad/story-toolkit/discussions).*
