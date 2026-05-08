
# 📖 API Reference

Complete reference for all classes, methods, and parameters in Story Development Toolkit v2.2.2.

---

## 📋 Table of Contents

- [StoryToolkit](#storytoolkit) — Main interface
- [LLM Layer](#llm-layer) — Optional AI integration (v2.0.0)
- [Memory Layer](#memory-layer) — SQLite persistence (v2.1.0)
- [Exporters](#exporters) — PDF, EPUB, HTML export (v2.2.0)
- [Templates](#templates) — Pre-built story structures (v2.2.1)
- [CLI Tool](#cli-tool) — Command-line interface (v2.2.2)
- [StoryEngine](#storyengine) — Core story engine (v1.0.0)
- [Character](#character) — Character management (v1.0.0)
- [Plot](#plot) — Plot structure (v1.0.0)
- [WorldBuilder](#worldbuilder) — World building (v1.0.0)
- [CharacterGenerator](#charactergenerator) — Character generator (v1.0.0)
- [PlotGenerator](#plotgenerator) — Plot generator (v1.0.0)
- [DialogueGenerator](#dialoguegenerator) — Dialogue generator (v1.0.0 + v2.0.0)
- [CoherenceChecker](#coherencechecker) — Coherence analysis (v1.0.0)
- [TextAnalyzer](#textanalyzer) — Text analysis (v1.0.0)
- [Utility Functions](#utility-functions) — Helper functions (v1.0.0)

---

## StoryToolkit

Main class providing unified access to all toolkit features.

### Import

```python
from story_toolkit import StoryToolkit

# Basic (v1.0.0 compatible)
toolkit = StoryToolkit()

# With LLM support (v2.0.0)
toolkit = StoryToolkit(llm_backend=llm)

# With Memory support (v2.1.0)
toolkit = StoryToolkit(memory_backend="sqlite", db_path="stories.db")

# With everything (v2.2.2)
toolkit = StoryToolkit(llm_backend=llm, memory_backend="sqlite")
```

### Attributes

| Attribute | Type | Version | Description |
|-----------|------|---------|-------------|
| `engine` | StoryEngine | v1.0.0 | Core story engine |
| `character_gen` | CharacterGenerator | v1.0.0 | Character generator |
| `plot_gen` | PlotGenerator | v1.0.0 | Plot generator |
| `dialogue_gen` | DialogueGenerator | v1.0.0 | Dialogue generator |
| `coherence_checker` | CoherenceChecker | v1.0.0 | Coherence analyzer |
| `text_analyzer` | TextAnalyzer | v1.0.0 | Text analysis tool |

### Methods

| Method | Version | Description |
|--------|---------|-------------|
| `create_story(genre, theme, complexity=3)` | v1.0.0 | Create a new story framework |
| `add_character_to_story(story, name, role)` | v1.0.0 | Add a character to a story |
| `check_story_coherence(story_data)` | v1.0.0 | Check story coherence |
| `generate_full_story(genre, theme, num_characters=3, use_advanced_dialogue=False)` | v1.0.0 | Generate a complete story |
| `export_story(story, format="json", filename=None)` | v1.0.0 | Export story to file |
| `get_llm_status()` | v2.0.0 | Get LLM backend status |
| `generate_advanced_dialogue(speaker, listener, context, style, num_lines)` | v2.0.0 | Generate dialogue using LLM |
| `use_template(template_name, genre=None, theme=None)` | v2.2.1 | Create story from template |
| `list_templates()` | v2.2.1 | List all available templates |
| `add_event(chapter, description, event_type, importance)` | v2.1.0 | Add event to timeline |
| `get_timeline()` | v2.1.0 | Get story timeline |
| `list_stored_stories()` | v2.1.0 | List stories in database |
| `load_story_from_memory(story_id)` | v2.1.0 | Load story from database |
| `close_memory()` | v2.1.0 | Close database connection |

### Example

```python
toolkit = StoryToolkit()

# Create story (v1.0.0)
story = toolkit.create_story("fantasy", "courage", complexity=4)

# Add character (v1.0.0)
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")

# Use template (v2.2.1)
story = toolkit.use_template("hero_journey", genre="fantasy")

# Add event to timeline (v2.1.0)
toolkit.add_event(1, "Hero finds map", "plot", 9)

# Check coherence (v1.0.0)
report = toolkit.check_story_coherence(story)
print(f"Score: {report['overall_score']:.0%}")

# Export (v1.0.0)
toolkit.export_story(story, format="json", filename="my_story")
```

---

## LLM Layer (v2.0.0)

Optional integration with Large Language Models.

### Import

```python
from story_toolkit.llm import LLMFactory, LLMProvider, LLMConfig
```

### LLMProvider Enum

| Provider | Value | Description |
|----------|-------|-------------|
| `OPENAI` | "openai" | OpenAI GPT models |
| `ANTHROPIC` | "anthropic" | Anthropic Claude models |
| `LOCAL` | "local" | Local models (Ollama, llama.cpp) |
| `MOCK` | "mock" | Mock backend for testing |

### LLMFactory

```python
# Mock backend (no API key)
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)

# OpenAI backend
llm = LLMFactory.create_backend(
    provider=LLMProvider.OPENAI,
    api_key="sk-...",
    model="gpt-3.5-turbo",
    temperature=0.8
)

# Local backend (Ollama)
llm = LLMFactory.create_backend(
    provider=LLMProvider.LOCAL,
    model="llama2",
    temperature=0.7
)
```

---

## Memory Layer (v2.1.0)

SQLite database for persistent story storage.

### Import

```python
from story_toolkit.memory import MemoryManager, SQLiteMemory
```

### MemoryManager Methods

| Method | Description |
|--------|-------------|
| `create_story(name, genre, theme, description)` | Create new story |
| `get_story(story_id)` | Get story by ID |
| `list_stories()` | List all stories |
| `delete_story(story_id)` | Delete story |
| `add_event(story_id, chapter, description, event_type, importance)` | Add event to timeline |
| `get_timeline(story_id)` | Get story timeline |
| `add_character(story_id, name, role, traits)` | Add character |
| `get_characters(story_id)` | Get all characters |
| `check_consistency(story_id)` | Check story consistency |
| `search(story_id, query)` | Search events |

### Example

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit(memory_backend="sqlite", db_path="stories.db")

story = toolkit.create_story("fantasy", "courage", save_to_memory=True)
toolkit.add_event(1, "Hero finds map", "plot", 9)

# View timeline
for event in toolkit.get_timeline():
    print(f"Ch.{event.chapter}: {event.description}")

# List all stories
for s in toolkit.list_stored_stories():
    print(f"{s.name} (ID: {s.id})")
```

---

## Exporters (v2.2.0)

Export stories to multiple formats.

### Import

```python
from story_toolkit.exporters import PDFExporter, EPUBExporter, HTMLExporter
from story_toolkit.exporters import ExportConfig, PDFStyle, HTMLTemplate
from story_toolkit.exporters import to_bionic
```

### PDFExporter

```python
config = ExportConfig(title="My Story", author="Me", pdf_style=PDFStyle.PRINT)
exporter = PDFExporter(config)
exporter.export(story, "my_story.pdf")
```

**PDF Styles:**

| Style | Use Case |
|-------|----------|
| `PRINT` | Standard print books |
| `MANUSCRIPT` | Publisher submission |
| `EBOOK` | Screen reading |

### EPUBExporter

```python
config = ExportConfig(title="My Story", author="Me")
exporter = EPUBExporter(config)
exporter.export(story, "my_story.epub")
```

### HTMLExporter

```python
config = ExportConfig(title="My Story", author="Me", html_template=HTMLTemplate.MODERN)
exporter = HTMLExporter(config)
exporter.export(story, "my_story.html")
```

**HTML Templates:**

| Template | Description |
|----------|-------------|
| `MODERN` | Responsive, colorful |
| `CLASSIC` | Book-style with dropcaps |
| `DARK` | Night reading mode |
| `MINIMAL` | Clean and lightweight |

### Bionic Reading

```python
text = "This is a normal sentence."
bionic = to_bionic(text, strength=1)  # Bold first letter
bionic_html = to_bionic(text, as_html=True)  # HTML output
```

---

## Templates (v2.2.1)

Pre-built story structures.

### Available Templates

| Template | Genre | Stages | Description |
|----------|-------|--------|-------------|
| `hero_journey` | Fantasy/Adventure | 12 | Campbell's monomyth |
| `three_act` | General | 3 | Standard 3-act structure |
| `mystery_clues` | Mystery | 5 | Detective story |
| `romance_beat` | Romance | 15 | 15-beat romance |
| `horror_cycle` | Horror | 6 | Classic horror |

### Usage

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()

# Create story from template
story = toolkit.use_template("hero_journey", genre="fantasy", theme="redemption")

# List all templates
templates = toolkit.list_templates()
for t in templates:
    print(f"{t['name']}: {t['stage_count']} stages")

# Get template info
info = toolkit.get_template_info("hero_journey")
print(f"Stages: {info['stage_count']}")
```

---

## CLI Tool (v2.2.2)

Command-line interface.

### Commands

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

## StoryEngine (v1.0.0)

Core story creation and management engine.

### Import

```python
from story_toolkit.core.story_engine import StoryEngine

engine = StoryEngine()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `create_story_outline(genre, theme)` | str, str | Create story outline |
| `add_chapter(title, content=None)` | str, dict | Add a new chapter |
| `get_story_progress()` | — | Get progress statistics |
| `set_story_metadata(title, author, description)` | str, str, str | Update metadata |
| `validate_structure()` | — | Validate and return issues |

---

## Character (v1.0.0)

Character creation and management.

### Import

```python
from story_toolkit.core.character import Character

hero = Character(name="Elena", age=32, role="protagonist")
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `add_trait(trait)` | str | Add personality trait |
| `add_goal(goal)` | str | Add character goal |
| `add_skill(skill)` | str | Add skill |
| `add_weakness(weakness)` | str | Add weakness |
| `add_fear(fear)` | str | Add fear |
| `add_relationship(name, type, strength=5)` | str, str, int | Add relationship |
| `advance_arc()` | — | Advance arc stage |
| `to_dict()` | — | Convert to dictionary |

---

## Plot (v1.0.0)

Plot structure management.

### Import

```python
from story_toolkit.core.plot import Plot

plot = Plot()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `add_plot_point(title, description, chapter, importance)` | str, str, int, int | Add plot point |
| `add_subplot(title, description, connected_characters)` | str, str, list | Add subplot |
| `connect_plot_points(point1_id, point2_id)` | str, str | Connect points |
| `get_plot_timeline()` | — | Get timeline |

---

## WorldBuilder (v1.0.0)

World building system.

### Import

```python
from story_toolkit.core.world_builder import WorldBuilder

world = WorldBuilder()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `create_world(name, world_type)` | str, str | Create world |
| `add_location(name, description, location_type)` | str, str, str | Add location |
| `add_rule(category, rule)` | str, str | Add rule |
| `add_faction(name, description, goals)` | str, str, list | Add faction |
| `generate_world(genre)` | str | Generate template |

---

## CharacterGenerator (v1.0.0)

Random character generator.

### Import

```python
from story_toolkit.generators.character_generator import CharacterGenerator

gen = CharacterGenerator()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `generate_character(role, complexity)` | str, int | Generate character |
| `generate_ensemble(num)` | int | Generate group |
| `generate_with_backstory(role, theme)` | str, str | Generate with backstory |

---

## PlotGenerator (v1.0.0)

Plot generator.

### Import

```python
from story_toolkit.generators.plot_generator import PlotGenerator

gen = PlotGenerator()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `generate_plot(genre, complexity)` | str, int | Generate plot |
| `suggest_twist(current_plot)` | list | Suggest twist |

---

## DialogueGenerator (v1.0.0 + v2.0.0)

Generates dialogues with optional LLM support.

### Import

```python
from story_toolkit.generators.dialogue_generator import DialogueGenerator

# Template-based (v1.0.0)
gen = DialogueGenerator()

# With LLM (v2.0.0)
gen = DialogueGenerator(llm_backend=llm)
```

### Methods

| Method | Version | Description |
|--------|---------|-------------|
| `generate_dialogue(char1, char2, context, mood, num_lines, use_advanced, style)` | v1.0.0 | Generate dialogue |
| `has_llm()` | v2.0.0 | Check LLM availability |
| `get_llm_info()` | v2.0.0 | Get LLM info |

---

## CoherenceChecker (v1.0.0)

Analyzes story coherence.

```python
from story_toolkit.nlp.coherence_checker import CoherenceChecker

checker = CoherenceChecker()
report = checker.generate_coherence_report(story_data)
print(f"Score: {report['overall_score']:.0%}")
```

---

## TextAnalyzer (v1.0.0)

Analyzes text characteristics.

```python
from story_toolkit.nlp.text_analyzer import TextAnalyzer

analyzer = TextAnalyzer()
analysis = analyzer.analyze_text("The old house stood on the hill.")
print(f"Readability: {analysis['readability_score']}")
```

---

## Utility Functions (v1.0.0)

Helper functions for file operations.

```python
from story_toolkit.utils.helpers import save_story, load_story, export_to_markdown

save_story(story_data, "my_story.json")
loaded = load_story("my_story.json")
export_to_markdown(story_data, "my_story.md")
```

---

## Version Summary

| Version | Added Features |
|---------|----------------|
| **v1.0.0** | Core (Character, Plot, World, Dialogue, Coherence) |
| **v2.0.0** | LLM Layer (OpenAI, Anthropic, Local, Mock) |
| **v2.1.0** | Memory Layer (SQLite, Timeline) |
| **v2.2.0** | Exporters (PDF, EPUB, HTML, Bionic) |
| **v2.2.1** | Templates (5 pre-built structures) |
| **v2.2.2** | CLI Tool |

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [LLM Integration](LLM-Integration)
- [Memory Guide](Memory-Guide)
- [Export Guide](Export-Guide)
- [Templates Guide](Templates-Guide)
- [CLI Guide](CLI-Guide)
- [Examples](Examples)
- [FAQ](FAQ)

---

*For detailed documentation, visit the [API Documentation Page](https://miladrezanezhad.github.io/story-toolkit/eng/api.html).*
