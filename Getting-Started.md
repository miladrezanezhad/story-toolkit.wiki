
# 🚀 Getting Started

Build your first story with Story Development Toolkit in 5 minutes.

---

## 🎯 Overview

This guide walks you through creating a complete story with characters, dialogue, and coherence checking.

**Version Features:**
- **v1.0.0**: Core features (Character, Plot, World, Dialogue)
- **v2.0.0**: AI-powered dialogue (LLM)
- **v2.1.0**: SQLite memory storage
- **v2.2.0**: Export to PDF, EPUB, HTML
- **v2.2.1**: Pre-built story templates
- **v2.2.2**: CLI tool

---

## 📋 Prerequisites

- [Installation](Installation) completed
- Python 3.11 or higher (3.8+ for v1.0.0)
- Basic Python knowledge

---

## Step 1: Import the Library

```python
from story_toolkit import StoryToolkit

# Basic toolkit (v1.0.0 compatible)
toolkit = StoryToolkit()
```

The `StoryToolkit` class gives you access to all features.

---

## Step 2: Create a Story

```python
# Create a fantasy story
story = toolkit.create_story(
    genre="fantasy",
    theme="courage",
    complexity=4
)

print(story["metadata"]["genre"])      # "fantasy"
print(story["metadata"]["theme"])      # "courage"
```

### Available Genres (v1.0.0)

| Genre | Description |
|-------|-------------|
| `fantasy` | Magic, kingdoms, mythical creatures |
| `mystery` | Crime, investigation, suspense |
| `romance` | Love, relationships, drama |
| `adventure` | Exploration, quests, treasure |
| `sci_fi` | Technology, space, future |

---

## Step 3: Add Characters (v1.0.0)

```python
# Add hero
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")
hero.add_trait("determined")
hero.add_goal("Save the kingdom")
hero.add_skill("sword_mastery")

# Add villain
villain = toolkit.add_character_to_story(story, "Morgan", "antagonist")
villain.add_trait("manipulative")
villain.add_goal("Control the kingdom")

# Create relationship
hero.add_relationship("Morgan", "enemy", strength=9)
```

### Available Roles

| Role | Description |
|------|-------------|
| `protagonist` | Main hero of the story |
| `antagonist` | Main villain or obstacle |
| `supporting` | Side character, ally |
| `mentor` | Guide, teacher, wise figure |

---

## Step 4: Generate Dialogue

### Basic Dialogue (v1.0.0 - Template-based)

```python
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Kai", "Morgan",
    context="conflict",
    mood="tense"
)

for line in dialogue:
    print(line)
```

**Output:**
```
Kai: I can't believe you would do this!
Morgan: You left me no choice.
Kai: There's always a choice. You just chose wrong.
```

### Advanced Dialogue with AI (v2.0.0)

```python
from story_toolkit.llm import LLMFactory, LLMProvider

# Create LLM backend (Mock for testing)
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit_ai = StoryToolkit(llm_backend=llm)

# Generate advanced dialogue
advanced = toolkit_ai.dialogue_gen.generate_dialogue(
    "Kai", "Morgan",
    context="final_battle",
    use_advanced=True,
    style="dramatic",
    num_lines=8
)

for line in advanced:
    print(line)
```

### Dialogue Contexts

| Context | Use For |
|---------|---------|
| `conflict` | Arguments, fights |
| `revelation` | Revealing secrets |
| `emotional` | Heartfelt moments |
| `romantic` | Love scenes |
| `mysterious` | Suspense, intrigue |

### Dialogue Styles (v2.0.0)

| Style | Description |
|-------|-------------|
| `natural` | Everyday conversation |
| `dramatic` | Intense, emotional scenes |
| `poetic` | Beautiful, lyrical language |
| `humorous` | Funny, witty exchanges |

---

## Step 5: Use Pre-built Templates (v2.2.1)

```python
# Create story using Hero's Journey template (12 stages)
story = toolkit.use_template("hero_journey", genre="fantasy", theme="redemption")

# List all available templates
templates = toolkit.list_templates()
for t in templates:
    print(f"{t['name']}: {t['stage_count']} stages")
```

**Available Templates:**

| Template | Genre | Stages | Description |
|----------|-------|--------|-------------|
| `hero_journey` | Fantasy/Adventure | 12 | Campbell's monomyth |
| `three_act` | General | 3 | Standard 3-act structure |
| `mystery_clues` | Mystery | 5 | Detective story structure |
| `romance_beat` | Romance | 15 | 15-beat romance structure |
| `horror_cycle` | Horror | 6 | Classic horror structure |

---

## Step 6: Save to Memory (v2.1.0)

```python
# Enable SQLite memory
toolkit = StoryToolkit(memory_backend="sqlite", db_path="stories.db")

# Create story with auto-save
story = toolkit.create_story("fantasy", "courage", save_to_memory=True)

# Add events to timeline
toolkit.add_event(1, "Hero discovers map", "plot", 9)
toolkit.add_event(2, "Villain attacks village", "conflict", 10)

# View timeline
for event in toolkit.get_timeline():
    print(f"Chapter {event.chapter}: {event.description}")
```

---

## Step 7: Export to PDF (v2.2.0)

```python
from story_toolkit.exporters import PDFExporter, ExportConfig, PDFStyle

config = ExportConfig(
    title="My Fantasy Story",
    author="Kai",
    pdf_style=PDFStyle.PRINT
)
exporter = PDFExporter(config)
exporter.export(story, "my_story.pdf")
```

**PDF Styles:**

| Style | Use Case |
|-------|----------|
| `PRINT` | Standard print books |
| `MANUSCRIPT` | Publisher submission |
| `EBOOK` | Screen reading |

---

## Step 8: Export to HTML (v2.2.0)

```python
from story_toolkit.exporters import HTMLExporter, ExportConfig, HTMLTemplate

config = ExportConfig(
    title="My Story",
    author="Kai",
    html_template=HTMLTemplate.MODERN
)
exporter = HTMLExporter(config)
exporter.export(story, "my_story.html")
```

**HTML Templates:**

| Template | Description |
|----------|-------------|
| `MODERN` | Responsive, colorful design |
| `CLASSIC` | Book-style with dropcaps |
| `DARK` | Night reading mode |
| `MINIMAL` | Clean and lightweight |

---

## Step 9: Use CLI Tool (v2.2.2)

```bash
# Create a new story
story-toolkit story new --genre fantasy --theme courage

# List available templates
story-toolkit template list

# Use a template
story-toolkit template use hero_journey --output story.json

# Export to PDF (coming soon in CLI)
```

---

## Step 10: Check Story Coherence (v1.0.0)

```python
report = toolkit.check_story_coherence(story)

print(f"Coherence Score: {report['overall_score']:.0%}")

if report['plot_holes']:
    print("\n⚠️ Plot Holes:")
    for hole in report['plot_holes']:
        print(f"  - {hole}")

if report['recommendations']:
    print("\n💡 Recommendations:")
    for rec in report['recommendations']:
        print(f"  - {rec}")
```

**Output:**
```
Coherence Score: 100%

💡 Recommendations:
  - Story appears coherent - maintain this quality throughout!
```

---

## 🎯 Complete Examples

### Example 1: Basic Story (v1.0.0)

```python
from story_toolkit import StoryToolkit
from story_toolkit.utils.helpers import save_story

toolkit = StoryToolkit()
story = toolkit.create_story("fantasy", "courage", complexity=4)

hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")
hero.add_goal("Save the kingdom")

villain = toolkit.add_character_to_story(story, "Morgan", "antagonist")
villain.add_trait("manipulative")

dialogue = toolkit.dialogue_gen.generate_dialogue("Kai", "Morgan", "conflict")
for line in dialogue:
    print(line)

report = toolkit.check_story_coherence(story)
print(f"\n✅ Coherence Score: {report['overall_score']:.0%}")

save_story(story, "my_story.json")
```

### Example 2: With AI Dialogue (v2.0.0)

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit = StoryToolkit(llm_backend=llm)

story = toolkit.create_story("fantasy", "courage")

hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")

dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Kai", "Villain",
    context="final_battle",
    use_advanced=True,
    style="dramatic",
    num_lines=8
)

for line in dialogue:
    print(line)

print(f"LLM Status: {toolkit.get_llm_status()}")
```

### Example 3: With Template and Export (v2.2.1 + v2.2.0)

```python
from story_toolkit import StoryToolkit
from story_toolkit.exporters import PDFExporter, ExportConfig, PDFStyle

toolkit = StoryToolkit()

# Use template
story = toolkit.use_template("hero_journey", genre="fantasy", theme="courage")

# Add custom character
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")

# Export to PDF
config = ExportConfig(title="My Epic Story", author="Kai", pdf_style=PDFStyle.PRINT)
exporter = PDFExporter(config)
exporter.export(story, "epic_story.pdf")

print("✅ Story created and exported!")
```

### Example 4: With Memory (v2.1.0)

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit(memory_backend="sqlite", db_path="stories.db")

story = toolkit.create_story("fantasy", "courage", save_to_memory=True)

toolkit.add_event(1, "Hero finds ancient map", "plot", 9)
toolkit.add_event(2, "Villain attacks village", "conflict", 10)

print("Story saved to database!")

# Later, load it back
loaded = toolkit.load_story_from_memory(toolkit.get_current_story_id())
print(f"Loaded: {loaded['metadata']['name']}")
```

---

## 🎮 Run Built-in Examples

```bash
# Basic example (v1.0.0)
python -m examples.simple_example

# Complete demo (v1.0.0)
python -m examples.example

# Advanced features with LLM (v2.0.0)
python -m examples.advanced_example
```

---

## 📖 Next Steps

Now that you've created your first story:

1. Read the [API Reference](API-Reference) for detailed documentation
2. Check out [LLM Integration](LLM-Integration) for AI features (v2.0.0)
3. Learn [Memory Guide](Memory-Guide) for persistence (v2.1.0)
4. Explore [Export Guide](Export-Guide) for formats (v2.2.0)
5. Try [Templates Guide](Templates-Guide) (v2.2.1)
6. Use [CLI Guide](CLI-Guide) (v2.2.2)
7. See [Examples](Examples) for more code samples
8. Read [FAQ](FAQ) for common questions

---

## 🔗 Related Pages

- [Installation](Installation)
- [LLM Integration](LLM-Integration) (v2.0.0)
- [Memory Guide](Memory-Guide) (v2.1.0)
- [Export Guide](Export-Guide) (v2.2.0)
- [Templates Guide](Templates-Guide) (v2.2.1)
- [CLI Guide](CLI-Guide) (v2.2.2)
- [API Reference](API-Reference)
- [Examples](Examples)
- [FAQ](FAQ)

