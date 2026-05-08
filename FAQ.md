
# ❓ Frequently Asked Questions

Common questions and answers about Story Development Toolkit v2.0.0.

---

## 📋 General Questions

### What is Story Development Toolkit?

Story Development Toolkit is a comprehensive Python library that helps writers and developers generate engaging and coherent stories. It provides tools for character creation, plot generation, dialogue writing, world building, and story coherence analysis. **NEW in v2.0.0:** Optional LLM integration for advanced dialogue generation!

### Is it free to use?

Yes! Story Development Toolkit is completely free and open-source under the MIT License. You can use it for personal, educational, or commercial projects.

### What Python version do I need?

**v2.0.0 requires Python 3.11 or higher.** If you need Python 3.8-3.10, please use v1.0.0.

```bash
pip install story-toolkit==1.0.0
```

### Does it require an API key or internet connection?

**No.** Everything runs locally on your machine for basic features. The optional LLM features (v2.0.0) do require API keys for OpenAI/Anthropic, but local LLM (Ollama) works completely offline and free!

### Can I use it for commercial projects?

Absolutely! The MIT License allows commercial use. You can integrate it into your applications, games, or writing tools.

---

## 🤖 LLM & AI Features (NEW in v2.0.0)

### What is LLM support?

LLM (Large Language Model) support allows you to use AI models like OpenAI's GPT-4, Anthropic's Claude, or local models like Llama 2 for generating more natural, creative, and context-aware dialogues.

### Do I need an API key?

| Backend | API Key Required | Cost |
|---------|------------------|------|
| **Mock** | ❌ No | Free (for testing) |
| **OpenAI** | ✅ Yes | Paid (per token) |
| **Anthropic** | ✅ Yes | Paid (per token) |
| **Local (Ollama)** | ❌ No | **Free!** |

### How do I use LLM features?

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Create backend (Mock for testing, no API key)
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)

# Create toolkit with LLM
toolkit = StoryToolkit(llm_backend=llm)

# Generate advanced dialogue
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

Yes! With Ollama, you can run models like Llama 2, Mistral, or Phi completely free and offline:

```bash
# Install Ollama
ollama pull llama2

# Use in code
llm = LLMFactory.create_backend(
    provider=LLMProvider.LOCAL,
    model="llama2"
)
```

### How do I check if LLM is working?

```python
status = toolkit.get_llm_status()
print(status)  # {'available': True, 'provider': 'mock', 'model': 'mock'}

# Check DialogueGenerator
if toolkit.dialogue_gen.has_llm():
    info = toolkit.dialogue_gen.get_llm_info()
    print(f"Using {info['provider']}")
```

### Is v1.0.0 code still compatible with v2.0.0?

**Yes! 100% backward compatible.** All your existing v1.0.0 code will work unchanged. LLM features are completely optional.

---

## 🎯 Features & Capabilities

### What genres are supported?

Five genres are supported out of the box:

| Genre | Plot Style |
|-------|------------|
| `fantasy` | Hero's Journey |
| `mystery` | Investigation |
| `romance` | Relationship Development |
| `adventure` | Quest/Expedition |
| `sci_fi` | Discovery/Contact |

### How many characters can I create?

There is no limit. You can create as many characters as your story needs.

### Does it generate full stories automatically?

Yes! Use `generate_full_story()` to create a complete story with characters, plot, dialogue, and coherence checking — all in one call.

```python
# Basic (v1 style)
story = toolkit.generate_full_story("fantasy", "courage", num_characters=4)

# With AI dialogue (NEW in v2)
story = toolkit.generate_full_story(
    "fantasy", "courage", 
    num_characters=4,
    use_advanced_dialogue=True
)
```

---

## 🔧 Installation & Setup

### How do I install v2.0.0?

```bash
# Basic installation (no LLM)
pip install story-toolkit

# With OpenAI support
pip install story-toolkit[openai]

# With Anthropic support
pip install story-toolkit[anthropic]

# With local LLM support (free)
pip install story-toolkit[local]

# All backends
pip install story-toolkit[all]
```

### How do I upgrade from v1.0.0?

```bash
pip install --upgrade story-toolkit
```

No code changes needed! Your existing code continues to work.

### Why am I getting "Module not found" errors for LLM?

You need to install the specific backend:

```bash
# For OpenAI
pip install story-toolkit[openai]

# For Anthropic
pip install story-toolkit[anthropic]

# For local LLM
pip install story-toolkit[local]
```

### Does it work on Windows/Mac/Linux?

Yes! It works on all major operating systems: Windows, macOS, and Linux.

---

## 💡 Usage & Examples

### How do I create my first story with AI?

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Setup LLM (Mock for testing)
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm)

# Create story with AI dialogue
story = toolkit.generate_full_story(
    genre="fantasy",
    theme="courage",
    use_advanced_dialogue=True
)

# Generate advanced dialogue
dialogue = toolkit.generate_advanced_dialogue(
    "Hero", "Villain",
    context="battle",
    style="dramatic"
)
```

### Can I mix basic and advanced dialogue?

Yes! The `use_advanced` parameter lets you choose per call:

```python
# Template-based (v1 style)
basic = toolkit.dialogue_gen.generate_dialogue("A", "B", use_advanced=False)

# AI-powered (v2 style)
advanced = toolkit.dialogue_gen.generate_dialogue("A", "B", use_advanced=True)
```

### How do I export my story?

```python
# As JSON
toolkit.export_story(story, format="json", filename="my_story")

# As Markdown
toolkit.export_story(story, format="markdown", filename="my_story")
```

---

## 🐛 Troubleshooting

### The coherence score is 0%. Is that normal?

The coherence checker is designed to find issues in sample data. A low score means it detected problems — that's what it's for! Use the recommendations to improve your story.

### Why are LLM dialogues not working?

1. Check if LLM backend is configured:
   ```python
   print(toolkit.get_llm_status())
   ```

2. For OpenAI/Anthropic, verify your API key:
   ```python
   import os
   print(os.environ.get("OPENAI_API_KEY"))
   ```

3. For local LLM, ensure Ollama is running:
   ```bash
   ollama list
   ```

### How do I run the included examples?

```bash
# Basic examples (v1)
python -m examples.simple_example
python -m examples.example

# Advanced examples with LLM (v2)
python -m examples.advanced_example
```

### "No module named story_toolkit.llm"

Make sure you have the latest version:

```bash
pip install --upgrade story-toolkit
```

---

## 🔄 Upgrading from v1.0.0

### Will my existing code break?

**No.** v2.0.0 is fully backward compatible. All your v1.0.0 code will work exactly as before.

### How do I start using LLM features?

You don't need to change existing code. Just optionally add LLM:

```python
# Old code still works
toolkit = StoryToolkit()
story = toolkit.create_story("fantasy", "courage")

# New: Add LLM for enhanced features (optional)
from story_toolkit.llm import LLMFactory, LLMProvider
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit_ai = StoryToolkit(llm_backend=llm)
```

### What's new in v2.0.0?

- ✅ Optional LLM integration
- ✅ 4 LLM backends (Mock, OpenAI, Anthropic, Local)
- ✅ Advanced dialogue with styles
- ✅ New methods: `get_llm_status()`, `has_llm()`, `get_llm_info()`
- ✅ Python 3.11+ requirement
- ✅ 100% backward compatible

---

## 🤝 Contributing

### How can I contribute?

See the [CONTRIBUTING.md](https://github.com/miladrezanezhad/story-toolkit/blob/main/CONTRIBUTING.md) file on GitHub for guidelines.

### How do I report a bug?

Open an [Issue](https://github.com/miladrezanezhad/story-toolkit/issues) on GitHub with:
- Python version
- Error message
- Steps to reproduce
- Whether you're using LLM features

---

## 📖 Documentation

### Where can I find full documentation?

- 📖 [API Reference](API-Reference) — Complete API docs
- 🚀 [Getting Started](Getting-Started) — Quick start guide
- 💡 [Examples](Examples) — Code examples
- 🤖 [LLM Integration](LLM-Integration) — AI features guide (NEW)
- 🇬🇧 [English Docs](https://miladrezanezhad.github.io/story-toolkit/eng/)
- 🇮🇷 [مستندات فارسی](https://miladrezanezhad.github.io/story-toolkit/fa-ir/)

### Is there documentation in other languages?

Yes! Full documentation is available in English and Persian (فارسی).

---

## 🔮 Future Plans

### What's coming next?

- **v2.1.0 planned:**
  - Export to EPUB/PDF formats
  - More LLM backends (Google Gemini, Cohere)
  - Pre-built story templates

- **v3.0.0 planned:**
  - Long-term memory with SQLite
  - Vector database for semantic search
  - Web-based story editor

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
- [LLM Integration](LLM-Integration) (NEW)
- [API Reference](API-Reference)
- [Examples](Examples)
- [Home](Home)

---

*Didn't find your answer? Open an [Issue](https://github.com/miladrezanezhad/story-toolkit/issues) or start a [Discussion](https://github.com/miladrezanezhad/story-toolkit/discussions).*
