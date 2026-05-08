
# 💡 Examples

Practical code examples for common use cases with Story Development Toolkit v2.2.2.

---

## 📋 Table of Contents

- [Simple Story](#simple-story) — v1.0.0
- [Fantasy Story](#fantasy-story) — v1.0.0
- [Mystery Story](#mystery-story) — v1.0.0
- [Romance Story](#romance-story) — v1.0.0
- [Sci-Fi Story](#sci-fi-story) — v1.0.0
- [Adventure Story](#adventure-story) — v1.0.0
- [World Building](#world-building-example) — v1.0.0
- [Character Ensemble](#character-ensemble) — v1.0.0
- [Dialogue Scene](#dialogue-scene) — v1.0.0
- [Coherence Check](#coherence-check) — v1.0.0
- **[NEW] Advanced Dialogue with AI** — v2.0.0
- **[NEW] LLM Integration** — v2.0.0
- **[NEW] Memory Storage** — v2.1.0
- **[NEW] Export to PDF** — v2.2.0
- **[NEW] Export to HTML** — v2.2.0
- **[NEW] Using Templates** — v2.2.1
- **[NEW] CLI Tool** — v2.2.2

---

## Simple Story (v1.0.0)

The quickest way to create a basic story.

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()

# Create story
story = toolkit.create_story("adventure", "discovery")

# Add hero
hero = toolkit.add_character_to_story(story, "Jack Stone", "protagonist")
hero.add_trait("brave")
hero.add_trait("determined")
hero.add_goal("Find the ancient treasure")

# Add villain
villain = toolkit.add_character_to_story(story, "Black Morgan", "antagonist")
villain.add_trait("ruthless")

# Generate dialogue
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Jack Stone", "Black Morgan",
    context="conflict"
)

for line in dialogue:
    print(line)

# Check coherence
report = toolkit.check_story_coherence(story)
print(f"Coherence: {report['overall_score']:.0%}")

# Save
toolkit.export_story(story, format="json", filename="adventure_story")
```

---

## Fantasy Story (v1.0.0)

Create a rich fantasy story with multiple characters.

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()

# Generate complete fantasy story
story = toolkit.generate_full_story(
    genre="fantasy",
    theme="courage",
    num_characters=4
)

# Display all characters
print("👥 Characters:")
for char in story['characters']:
    print(f"  • {char.name} ({char.role})")
    print(f"    Traits: {', '.join(char.personality_traits)}")
    print(f"    Goals: {', '.join(char.goals)}")

# Display plot info
plot = story['plot']
print(f"\n📚 Plot Stages: {len(plot['main_plot'])}")
print(f"🌀 Twists: {plot['twists']}")

# Display coherence
report = story['coherence_report']
print(f"\n🔍 Coherence: {report['overall_score']:.0%}")

# Save
toolkit.export_story(story, format="json", filename="fantasy_story")
```

---

## World Building Example (v1.0.0)

Detailed world building for a fantasy setting.

```python
from story_toolkit.core.world_builder import WorldBuilder

world = WorldBuilder()
world.create_world("Aethoria", "fantasy")

# Add locations
world.add_location("Crystal Spire", "Towering citadel", "city")
world.add_location("Verdant Depths", "Ancient forest", "forest")

# Add rules
world.add_rule("magical", "Only eclipse-born can wield magic")

# Add faction
world.add_faction("Shadow Guild", "Secret organization", goals=["control_magic"])

summary = world.get_world_summary()
print(f"Locations: {summary['total_locations']}")
```

---

## Dialogue Scene (v1.0.0)

Create different types of dialogue scenes.

```python
from story_toolkit.generators.dialogue_generator import DialogueGenerator

gen = DialogueGenerator()

dialogue = gen.generate_dialogue(
    "Hero", "Villain",
    context="conflict",
    mood="tense"
)

for line in dialogue:
    print(line)
```

---

## Coherence Check (v1.0.0)

Analyze story coherence with detailed reporting.

```python
from story_toolkit.nlp.coherence_checker import CoherenceChecker

checker = CoherenceChecker()
report = checker.generate_coherence_report(story_data)

print(f"Score: {report['overall_score']:.0%}")

if report['plot_holes']:
    for hole in report['plot_holes']:
        print(f"  - {hole}")
```

---

## 🔥 Advanced Dialogue with AI (v2.0.0)

Generate natural, dramatic, or poetic dialogues using AI.

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Create LLM backend (Mock for testing, no API key)
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm)

# Generate advanced dialogue
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Knight", "Dragon",
    context="final_battle",
    use_advanced=True,
    style="dramatic",
    num_lines=8
)

for line in dialogue:
    print(line)

# Check LLM status
print(toolkit.get_llm_status())
```

---

## 🔥 Memory Storage (v2.1.0)

Save stories to SQLite database with timeline events.

```python
from story_toolkit import StoryToolkit

# Enable memory
toolkit = StoryToolkit(memory_backend="sqlite", db_path="stories.db")

# Create story with auto-save
story = toolkit.create_story("fantasy", "courage", save_to_memory=True)

# Add events to timeline
toolkit.add_event(1, "Hero discovers map", "plot", 9)
toolkit.add_event(2, "Villain attacks village", "conflict", 10)

# View timeline
for event in toolkit.get_timeline():
    print(f"Chapter {event.chapter}: {event.description}")

# List all stories
for s in toolkit.list_stored_stories():
    print(f"{s.name} (ID: {s.id})")
```

---

## 🔥 Export to PDF (v2.2.0)

Export stories to PDF with multiple styles.

```python
from story_toolkit import StoryToolkit
from story_toolkit.exporters import PDFExporter, ExportConfig, PDFStyle

toolkit = StoryToolkit()
story = toolkit.create_story("fantasy", "courage")

# Export to PDF
config = ExportConfig(
    title="My Story",
    author="Me",
    pdf_style=PDFStyle.PRINT
)
exporter = PDFExporter(config)
exporter.export(story, "my_story.pdf")
```

**PDF Styles:** `PRINT` (books), `MANUSCRIPT` (publishers), `EBOOK` (screen)

---

## 🔥 Export to HTML (v2.2.0)

Export stories to HTML with multiple templates.

```python
from story_toolkit import StoryToolkit
from story_toolkit.exporters import HTMLExporter, ExportConfig, HTMLTemplate

toolkit = StoryToolkit()
story = toolkit.create_story("fantasy", "courage")

config = ExportConfig(
    title="My Story",
    author="Me",
    html_template=HTMLTemplate.MODERN
)
exporter = HTMLExporter(config)
exporter.export(story, "my_story.html")
```

**HTML Templates:** `MODERN`, `CLASSIC`, `DARK`, `MINIMAL`

---

## 🔥 Using Templates (v2.2.1)

Use pre-built story structures.

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()

# Create story using Hero's Journey template (12 stages)
story = toolkit.use_template("hero_journey", genre="fantasy", theme="redemption")

# List all templates
templates = toolkit.list_templates()
for t in templates:
    print(f"{t['name']}: {t['stage_count']} stages")

# Get template info
info = toolkit.get_template_info("hero_journey")
print(f"Stages: {info['stage_count']}")
```

**Available Templates:**

| Template | Stages | Genre |
|----------|--------|-------|
| `hero_journey` | 12 | Fantasy/Adventure |
| `three_act` | 3 | General |
| `mystery_clues` | 5 | Mystery |
| `romance_beat` | 15 | Romance |
| `horror_cycle` | 6 | Horror |

---

## 🔥 CLI Tool (v2.2.2)

Use command-line interface for quick story generation.

```bash
# Create a new story
story-toolkit story new --genre fantasy --theme courage

# Create with complexity
story-toolkit story new --genre sci_fi --theme survival --complexity 5

# Save to file
story-toolkit story new --genre fantasy --theme courage --output story.json

# List all templates
story-toolkit template list

# Use a template
story-toolkit template use hero_journey

# Use template with custom theme
story-toolkit template use three_act --theme redemption
```

---

## Complete Integration Example (All Versions)

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider
from story_toolkit.exporters import PDFExporter, ExportConfig, PDFStyle

# 1. Create toolkit with LLM and Memory (v2.0.0 + v2.1.0)
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm, memory_backend="sqlite", db_path="stories.db")

# 2. Create story using template (v2.2.1)
story = toolkit.use_template("hero_journey", genre="fantasy", theme="redemption")

# 3. Add custom characters (v1.0.0)
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")
hero.add_goal("Save the kingdom")

# 4. Generate advanced dialogue (v2.0.0)
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Kai", "Villain",
    context="final_battle",
    use_advanced=True,
    style="dramatic",
    num_lines=8
)

# 5. Add to timeline (v2.1.0)
toolkit.add_event(1, "Hero discovers map", "plot", 9)
toolkit.add_event(2, "Villain attacks village", "conflict", 10)

# 6. Check coherence (v1.0.0)
report = toolkit.check_story_coherence(story)
print(f"Coherence Score: {report['overall_score']:.0%}")

# 7. Export to PDF (v2.2.0)
config = ExportConfig(title="The Crystal Saga", author="Kai", pdf_style=PDFStyle.PRINT)
exporter = PDFExporter(config)
exporter.export(story, "crystal_saga.pdf")

# 8. Close memory connection
toolkit.close_memory()

print("✅ Complete story created with all features!")
```

---

## 🎮 Run Built-in Examples

```bash
# Simple example (v1.0.0)
python -m examples.simple_example

# Complete demo (v1.0.0)
python -m examples.example

# Advanced features (v2.0.0+)
python -m examples.advanced_example
```

---

## 📊 Feature Summary by Version

| Version | Features | Example |
|---------|----------|---------|
| **v1.0.0** | Core (Character, Plot, World, Dialogue) | `create_story()`, `add_character()` |
| **v2.0.0** | LLM, AI Dialogue | `use_advanced=True`, `LLMFactory` |
| **v2.1.0** | Memory, SQLite, Timeline | `memory_backend="sqlite"`, `add_event()` |
| **v2.2.0** | Export (PDF, EPUB, HTML) | `PDFExporter`, `HTMLExporter` |
| **v2.2.1** | Templates (5 structures) | `use_template()`, `list_templates()` |
| **v2.2.2** | CLI Tool | `story-toolkit story new` |

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [LLM Integration](LLM-Integration) (v2.0.0)
- [Memory Guide](Memory-Guide) (v2.1.0)
- [Export Guide](Export-Guide) (v2.2.0)
- [Templates Guide](Templates-Guide) (v2.2.1)
- [CLI Guide](CLI-Guide) (v2.2.2)
- [API Reference](API-Reference)
- [Installation](Installation)
- [FAQ](FAQ)

---

*More examples available in the [examples directory](https://github.com/miladrezanezhad/story-toolkit/tree/main/examples) on GitHub.*
