
---
<div align="center">

# 📚 Story Development Toolkit

### *Write Stories, Not Code — But You Can Do Both*

[![GitHub stars](https://img.shields.io/github/stars/miladrezanezhad/story-toolkit?style=social)](https://github.com/miladrezanezhad/story-toolkit)
[![PyPI version](https://img.shields.io/pypi/v/story-toolkit)](https://pypi.org/project/story-toolkit/)
[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

---

### 🚀 Quick Links

| [🏠 Home](Home) | [📦 Installation](Installation) | [🚀 Getting Started](Getting-Started) | [📖 API Reference](API-Reference) | [💡 Examples](Examples) | [❓ FAQ](FAQ) |
|:---:|:---:|:---:|:---:|:---:|:---:|

### 🤖 Features by Version

| Version | Features |
|:--------|:---------|
| **v1.0.0** | 🎭 Character | 📚 Plot | 💬 Dialogue | 🌍 World | 🔍 Coherence |
| **v2.0.0** | 🤖 LLM | 🎨 AI Dialogue | 🎭 4 Dialogue Styles | 🔧 Mock Backend |
| **v2.1.0** | 💾 SQLite Memory | 📅 Timeline Events | 💾 Story Persistence |
| **v2.2.0** | 📄 PDF Export | 📘 EPUB Export | 🌐 HTML Export | 👁️ Bionic Reading |
| **v2.2.1** | 📋 Hero's Journey | 🎬 3-Act | 🕵️ Mystery | 💕 Romance | 👻 Horror |
| **v2.2.2** | 💻 CLI Tool | 📝 story new | 📋 template list | 🔧 template use |

---

### 📊 Project Stats

```
╔═══════════════════════════════════════════════════════════════════╗
║                                                                   ║
║   ⭐ GitHub Stars: 1+                                            ║
║   📦 PyPI Downloads: Growing                                     ║
║   🧪 Tests: 30+ (100% passing)                                  ║
║   📚 Docs: English & Persian                                     ║
║   🐍 Python: 3.11+                                               ║
║   📄 License: MIT                                                ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

---

### 💡 Quick Examples

```python
# v1.0.0 - Core
from story_toolkit import StoryToolkit
toolkit = StoryToolkit()
story = toolkit.create_story("fantasy", "courage")

# v2.0.0 - AI Dialogue
from story_toolkit.llm import LLMFactory, LLMProvider
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm)
dialogue = toolkit.dialogue_gen.generate_dialogue("Hero", "Villain", use_advanced=True)

# v2.1.0 - Memory
toolkit = StoryToolkit(memory_backend="sqlite")
story = toolkit.create_story("fantasy", "courage", save_to_memory=True)

# v2.2.0 - Export
from story_toolkit.exporters import PDFExporter, ExportConfig
config = ExportConfig(title="My Story", author="Me")
exporter = PDFExporter(config)
exporter.export(story, "my_story.pdf")

# v2.2.1 - Templates
story = toolkit.use_template("hero_journey")

# v2.2.2 - CLI
# $ story-toolkit story new --genre fantasy --theme courage
```

---

### 🔗 Connect

| [<img src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/github.svg" width="20"> GitHub](https://github.com/miladrezanezhad/story-toolkit) | [<img src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/pypi.svg" width="20"> PyPI](https://pypi.org/project/story-toolkit/) | [<img src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/gmail.svg" width="20"> Issues](https://github.com/miladrezanezhad/story-toolkit/issues) | [<img src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/discord.svg" width="20"> Discussions](https://github.com/miladrezanezhad/story-toolkit/discussions) |
|:---:|:---:|:---:|:---:|

---

### 📝 Changelog Highlights

**v2.2.2** (Latest)
- ✅ CLI Tool
- ✅ 5 Pre-built Templates
- ✅ SQLite Memory
- ✅ PDF/EPUB/HTML Export
- ✅ LLM Integration

---

### 🙏 Support

If you find this project useful, please consider:

- ⭐ **Starring** the repository on GitHub
- 🐛 **Reporting bugs** via Issues
- 💡 **Suggesting features**
- 📝 **Improving documentation**
- 🔀 **Contributing** code

---

### 📄 License

```
MIT License

Copyright (c) 2026 Milad Rezanezhad

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

---

### 👤 Author

**Milad Rezanezhad**

- GitHub: [@miladrezanezhad](https://github.com/miladrezanezhad)
- Project: [story-toolkit](https://github.com/miladrezanezhad/story-toolkit)
- Email: milad.rezanezhad@example.com

---

<div align="center">
    <sub>
        Built with ❤️ for writers and developers
    </sub>
    <br>
    <sub>
        <a href="https://github.com/miladrezanezhad/story-toolkit">Story Development Toolkit</a> • 
        <a href="https://github.com/miladrezanezhad/story-toolkit/blob/main/LICENSE">MIT License</a>
    </sub>
    <br>
    <sub>
        <b>v2.2.2</b> — <i>Write Your Next Great Story</i>
    </sub>
</div>

---
