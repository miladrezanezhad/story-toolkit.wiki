

## 📄 **Wiki - FAQ**


# ❓ Frequently Asked Questions

Common questions and answers about Story Development Toolkit.

---

## 📋 General Questions

### What is Story Development Toolkit?

Story Development Toolkit is a comprehensive Python library that helps writers and developers generate engaging and coherent stories. It provides tools for character creation, plot generation, dialogue writing, world building, and story coherence analysis.

### Is it free to use?

Yes! Story Development Toolkit is completely free and open-source under the MIT License. You can use it for personal, educational, or commercial projects.

### What Python version do I need?

Python 3.11 or higher is required.

### Does it require an API key or internet connection?

No. Everything runs locally on your machine. No API keys, no internet connection required after installation.

### Can I use it for commercial projects?

Absolutely! The MIT License allows commercial use. You can integrate it into your applications, games, or writing tools.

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

### Can I create my own genres?

Currently, the five built-in genres are supported. Custom genre support is planned for a future release.

### Does it generate full stories automatically?

Yes! Use `generate_full_story()` to create a complete story with characters, plot, dialogue, and coherence checking — all in one call.

```python
story = toolkit.generate_full_story("fantasy", "courage", num_characters=4)
```

### Can I write stories in languages other than English?

The code and templates are in English, but you can use any language for character names, descriptions, goals, and custom content. The Persian documentation is fully available.

---

## 🔧 Installation & Setup

### How do I install it?

```bash
git clone https://github.com/miladrezanezhad/story-toolkit.git
cd story-toolkit
pip install -r requirements.txt
```

See the [Installation](Installation) page for detailed instructions.

### Why am I getting "Module not found" errors?

Make sure you're in the correct directory and have installed dependencies:

```bash
cd story-toolkit
pip install -r requirements.txt
pip install -e .
```

### Does it work on Windows/Mac/Linux?

Yes! It works on all major operating systems: Windows, macOS, and Linux.

### Why does spacy fail to install?

Spacy requires compilation. Try installing it separately:

```bash
pip install spacy --no-build-isolation
```

Or remove it from requirements.txt if you don't need it — the toolkit works without spacy.

### Can I install it with pip directly?

```bash
pip install -e .
```

This installs it as an editable package. PyPI support is coming soon.

---

## 💡 Usage & Examples

### How do I create my first story?

See the [Getting Started](Getting-Started) guide for a step-by-step tutorial.

### How do I export my story?

```python
# As JSON
toolkit.export_story(story, format="json", filename="my_story")

# As Markdown
toolkit.export_story(story, format="markdown", filename="my_story")

# As plain text
toolkit.export_story(story, format="txt", filename="my_story")
```

### Can I save and load stories?

Yes! Use the utility functions:

```python
from story_toolkit.utils.helpers import save_story, load_story

# Save
save_story(story, "my_story.json")

# Load later
loaded = load_story("my_story.json")
```

### How do I run the included examples?

```bash
python -m examples.simple_example
python -m examples.example
python -m examples.advanced_example
```

### Can I add custom attributes to characters?

Use the `add_trait()`, `add_skill()`, `add_goal()`, and other methods. The `metadata` field also accepts custom dictionaries.

---

## 🐛 Troubleshooting

### The coherence score is 0%. Is that normal?

The coherence checker is designed to find issues in sample data. A low score means it detected problems — that's what it's for! Use the recommendations to improve your story.

### Why are tests failing?

Run tests individually to identify the issue:

```bash
python -m tests.test_core
python -m tests.test_generators
python -m tests.test_nlp
```

Make sure all dependencies are installed correctly.

### pip is not recognized

Use `python -m pip` instead of `pip`:

```bash
python -m pip install -r requirements.txt
```

### Permission denied errors

Add the `--user` flag:

```bash
pip install --user -r requirements.txt
```

### "No module named story_toolkit"

Navigate to the project root directory first:

```bash
cd story-toolkit
pip install -e .
```

---

## 🤝 Contributing

### How can I contribute?

See the [CONTRIBUTING.md](https://github.com/miladrezanezhad/story-toolkit/blob/main/CONTRIBUTING.md) file on GitHub for guidelines.

### How do I report a bug?

Open an [Issue](https://github.com/miladrezanezhad/story-toolkit/issues) on GitHub with:
- Python version
- Error message
- Steps to reproduce
- Expected behavior

### Can I add new features?

Pull requests are welcome! Follow these steps:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a Pull Request

### Is there a code of conduct?

Yes. See the [CODE_OF_CONDUCT.md](https://github.com/miladrezanezhad/story-toolkit) file.

---

## 📖 Documentation

### Where can I find full documentation?

- 📖 [API Reference](API-Reference) — Complete API docs
- 🚀 [Getting Started](Getting-Started) — Quick start guide
- 💡 [Examples](Examples) — Code examples
- 🇬🇧 [English Docs](https://miladrezanezhad.github.io/story-toolkit/eng/)
- 🇮🇷 [مستندات فارسی](https://miladrezanezhad.github.io/story-toolkit/fa-ir/)

### Is there documentation in other languages?

Yes! Full documentation is available in English and Persian (فارسی).

### Where can I ask questions?

- [GitHub Issues](https://github.com/miladrezanezhad/story-toolkit/issues) — Bug reports
- [GitHub Discussions](https://github.com/miladrezanezhad/story-toolkit/discussions) — Community questions
- [Wiki](Home) — Extended documentation

---

## 🔮 Future Plans

### What's coming next?

- PyPI package for easy `pip install story-toolkit`
- More genres (horror, thriller, historical)
- GUI interface for non-programmers
- Export to more formats (PDF, EPUB)
- AI-powered story generation

### Will it remain free?

Yes! The project is and will remain free and open-source under MIT License.

---

## 📧 Contact

### How can I reach the author?

- GitHub: [@miladrezanezhad](https://github.com/miladrezanezhad)
- Project: [story-toolkit](https://github.com/miladrezanezhad/story-toolkit)
- Email: Open an issue for contact

---

## 🔗 Related Pages

- [Installation](Installation)
- [Getting Started](Getting-Started)
- [API Reference](API-Reference)
- [Examples](Examples)
- [Home](Home)

---

*Didn't find your answer? Open an [Issue](https://github.com/miladrezanezhad/story-toolkit/issues) or start a [Discussion](https://github.com/miladrezanezhad/story-toolkit/discussions).*
