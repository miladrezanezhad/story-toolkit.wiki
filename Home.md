# 📚 Story Development Toolkit Wiki

Welcome to the official documentation of **Story Development Toolkit**!

A comprehensive Python toolkit for generating engaging and coherent stories. Build characters, plots, dialogues, worlds, and check story coherence — all in one package.

---

## 🚀 Quick Navigation

| Page | Description |
|------|-------------|
| [Installation](Installation) | How to install the toolkit |
| [Getting Started](Getting-Started) | Build your first story in 5 minutes |
| [API Reference](API-Reference) | Complete reference for all classes and methods |
| [Examples](Examples) | Code examples for common use cases |
| [FAQ](FAQ) | Frequently asked questions |

---

## ✨ What Can You Do?

| Feature | Description |
|---------|-------------|
| 🎭 **Character Creation** | Build complex characters with traits, goals, skills, fears, and relationships |
| 📚 **Plot Generation** | Generate story structures for fantasy, mystery, romance, adventure, and sci-fi |
| 💬 **Dialogue Writing** | Create natural dialogues with context-aware templates |
| 🌍 **World Building** | Design detailed fictional worlds with locations, cultures, rules, and factions |
| 🔍 **Coherence Checking** | Identify plot holes, character inconsistencies, and timeline issues |
| 📊 **Text Analysis** | Analyze readability, pacing, dialogue balance, and vocabulary richness |

---

## ⚡ Quick Example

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

---

## 📦 Installation

```bash
git clone https://github.com/miladrezanezhad/story-toolkit.git
cd story-toolkit
pip install -r requirements.txt
```

---

## 🔗 Useful Links

| Link | Description |
|------|-------------|
| [GitHub Repository](https://github.com/miladrezanezhad/story-toolkit) | Source code and releases |
| [English Documentation](https://miladrezanezhad.github.io/story-toolkit/eng/) | Full docs in English |
| [Persian Documentation](https://miladrezanezhad.github.io/story-toolkit/fa-ir/) | مستندات فارسی |
| [Issues](https://github.com/miladrezanezhad/story-toolkit/issues) | Report bugs or suggest features |
| [Discussions](https://github.com/miladrezanezhad/story-toolkit/discussions) | Community discussions |

---

## 📊 Project Stats

| Metric | Value |
|--------|-------|
| Version | 1.0.0 |
| License | MIT |
| Python | 3.8+ |
| Tests | 53+ (100% pass) |
| Documentation | English & Persian |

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

---

*Built with ❤️ for writers and developers*
