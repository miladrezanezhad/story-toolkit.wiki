## 📄 **Wiki - API-Reference**


# 📖 API Reference

Complete reference for all classes, methods, and parameters in Story Development Toolkit.

---

## 📋 Table of Contents

- [StoryToolkit](#storytoolkit) — Main interface
- [StoryEngine](#storyengine) — Core story engine
- [Character](#character) — Character management
- [Plot](#plot) — Plot structure
- [WorldBuilder](#worldbuilder) — World building
- [CharacterGenerator](#charactergenerator) — Character generator
- [PlotGenerator](#plotgenerator) — Plot generator
- [DialogueGenerator](#dialoguegenerator) — Dialogue generator
- [CoherenceChecker](#coherencechecker) — Coherence analysis
- [TextAnalyzer](#textanalyzer) — Text analysis
- [Utility Functions](#utility-functions) — Helper functions

---

## StoryToolkit

Main class providing unified access to all toolkit features.

### Import

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()
```

### Methods

| Method | Description |
|--------|-------------|
| `create_story(genre, theme, complexity=3)` | Create a new story framework |
| `add_character_to_story(story, name, role)` | Add a character to a story |
| `check_story_coherence(story_data)` | Check story coherence |
| `generate_full_story(genre, theme, num_characters=3)` | Generate a complete story automatically |
| `export_story(story, format="json", filename=None)` | Export story to file |

### Example

```python
toolkit = StoryToolkit()

# Create story
story = toolkit.create_story(genre="fantasy", theme="courage", complexity=4)

# Add character
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")

# Check coherence
report = toolkit.check_story_coherence(story)
print(f"Score: {report['overall_score']:.0%}")

# Export
toolkit.export_story(story, format="json", filename="my_story")
```

---

## StoryEngine

Core story creation and management engine.

### Import

```python
from story_toolkit.core.story_engine import StoryEngine

engine = StoryEngine()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `create_story_outline(genre, theme)` | str, str | Create full story outline with five-act structure |
| `add_chapter(title, content=None)` | str, dict | Add a new chapter |
| `get_story_progress()` | — | Get progress statistics |
| `set_story_metadata(title, author, description)` | str, str, str | Update story metadata |
| `validate_structure()` | — | Validate and return issues list |

### Example

```python
engine = StoryEngine()

# Create outline
outline = engine.create_story_outline("fantasy", "courage")
print(outline["estimated_chapters"])  # 25

# Add chapter
chapter = engine.add_chapter("The Awakening", {"summary": "Hero begins journey"})
print(chapter["number"])  # 1

# Check progress
progress = engine.get_story_progress()
print(progress["total_chapters"])
```

---

## Character

Character creation and management with full attribute system.

### Import

```python
from story_toolkit.core.character import Character

hero = Character(name="Elena", age=32, role="protagonist")
```

### Constructor Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | str | Required | Character name |
| `age` | int | 0 | Character age |
| `role` | str | "supporting" | protagonist, antagonist, supporting, mentor |

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `add_trait(trait)` | str | Add personality trait |
| `remove_trait(trait)` | str | Remove personality trait |
| `add_goal(goal)` | str | Add character goal |
| `add_skill(skill)` | str | Add skill |
| `add_weakness(weakness)` | str | Add weakness |
| `add_fear(fear)` | str | Add fear |
| `add_motivation(motivation)` | str | Add motivation |
| `add_relationship(name, type, strength=5)` | str, str, int | Add relationship |
| `update_relationship_status(name, status)` | str, str | Update relationship status |
| `add_conflict(conflict_type)` | str | Create conflict, returns description |
| `get_character_arc()` | — | Get character development arc |
| `advance_arc()` | — | Advance arc stage |
| `get_strengths_weaknesses()` | — | Get strengths/weaknesses summary |
| `to_dict()` | — | Convert to dictionary |

### Relationship Types

| Type | Description |
|------|-------------|
| `friend` | Friendly relationship |
| `enemy` | Hostile relationship |
| `family` | Family bond |
| `mentor` | Teacher-student |
| `ally` | Alliance |
| `rival` | Competitive relationship |

### Conflict Types

| Type | Description |
|------|-------------|
| `internal` | Inner struggles and doubts |
| `external` | Outside forces and obstacles |
| `moral` | Ethical dilemmas |
| `relationship` | Tension in relationships |
| `societal` | Social expectations and norms |

### Arc Stages

```
initial → challenged → transformation → new_equilibrium
```

### Example

```python
hero = Character(name="Elena", age=32, role="protagonist")

# Add traits
hero.add_trait("brave")
hero.add_trait("intelligent")

# Add goals
hero.add_goal("Save the kingdom")
hero.add_goal("Find the lost artifact")

# Add skills
hero.add_skill("sword_mastery")
hero.add_skill("stealth")

# Add weaknesses
hero.add_weakness("overconfidence")

# Add fears
hero.add_fear("failure")

# Add relationships
hero.add_relationship("Villain", "enemy", strength=9)
hero.add_relationship("Mentor", "mentor", strength=10)

# Create conflict
conflict = hero.add_conflict("internal")
print(conflict)

# Advance arc
hero.advance_arc()
print(hero.arc_stage)  # "challenged"

# Convert to dict
data = hero.to_dict()
```

---

## Plot

Plot structure management system.

### Import

```python
from story_toolkit.core.plot import Plot

plot = Plot()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `add_plot_point(title, description, chapter, importance)` | str, str, int, int | Add plot point |
| `add_plot_point_to_structure(part, description)` | str, str | Add to structure section |
| `add_subplot(title, description, connected_characters)` | str, str, list | Add subplot |
| `connect_plot_points(point1_id, point2_id)` | str, str | Connect two plot points |
| `get_plot_summary()` | — | Get plot statistics |
| `get_plot_timeline()` | — | Get chronological timeline |
| `validate_plot()` | — | Validate and return issues |

### Example

```python
plot = Plot()

# Add plot points
point1 = plot.add_plot_point(
    "The Discovery",
    "Hero finds the ancient map",
    chapter=3,
    importance=8
)

point2 = plot.add_plot_point(
    "The Climax",
    "Final battle with the villain",
    chapter=18,
    importance=10
)

# Connect points
plot.connect_plot_points(point1.id, point2.id)

# Add subplot
subplot = plot.add_subplot(
    "Forbidden Love",
    "Hero falls for enemy's daughter",
    connected_characters=["Hero", "Princess"]
)

# Get timeline
timeline = plot.get_plot_timeline()
for event in timeline:
    print(f"Ch.{event['chapter']}: {event['title']}")

# Validate
issues = plot.validate_plot()
```

---

## WorldBuilder

World building and setting management system.

### Import

```python
from story_toolkit.core.world_builder import WorldBuilder

world = WorldBuilder()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `create_world(name, world_type)` | str, str | Initialize new world |
| `add_location(name, description, location_type)` | str, str, str | Add location |
| `connect_locations(location1, location2)` | str, str | Connect two locations |
| `add_rule(category, rule)` | str, str | Add world rule |
| `add_culture(name, description, customs)` | str, str, list | Add culture |
| `add_faction(name, description, goals)` | str, str, list | Add faction |
| `generate_world(genre)` | str | Auto-generate world template |
| `get_world_summary()` | — | Get world statistics |
| `validate_world()` | — | Validate and return issues |

### Location Types

| Type | Description |
|------|-------------|
| `city` | Urban settlement |
| `forest` | Wooded area |
| `mountains` | Mountain range |
| `underground` | Cave/dungeon |
| `wasteland` | Deserted area |
| `underwater_city` | Aquatic settlement |

### Rule Categories

| Category | Description |
|----------|-------------|
| `physical` | Physical laws |
| `magical` | Magic system |
| `social` | Social norms |
| `technological` | Technology level |

### Example

```python
world = WorldBuilder()

# Create world
world.create_world("Eldoria", "fantasy")

# Add locations
world.add_location("Crystal City", "Ancient metropolis", "city")
world.add_location("Shadow Forest", "Mysterious forest", "forest")
world.add_location("Thunder Mountains", "Storm peaks", "mountains")

# Connect locations
world.connect_locations("Crystal City", "Shadow Forest")

# Add rules
world.add_rule("physical", "Magic flows through crystal veins")
world.add_rule("magical", "Only eclipse-born can wield magic")
world.add_rule("social", "Council of Seven governs all")

# Add culture
world.add_culture(
    "Crystal Weavers",
    "Ancient crystal-wielding society",
    customs=["crystal_carving", "meditation"]
)

# Add faction
world.add_faction(
    "Shadow Guild",
    "Secret underground organization",
    goals=["control_magic", "overthrow_council"]
)

# Auto-generate
template = world.generate_world("fantasy")

# Summary
summary = world.get_world_summary()
print(f"Locations: {summary['total_locations']}")
print(f"Cultures: {summary['total_cultures']}")
print(f"Factions: {summary['total_factions']}")
```

---

## CharacterGenerator

Generates random or templated characters.

### Import

```python
from story_toolkit.generators.character_generator import CharacterGenerator

gen = CharacterGenerator()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `generate_character(role, complexity)` | str, int | Generate random character |
| `generate_ensemble(num)` | int | Generate balanced character ensemble |
| `generate_with_backstory(role, theme)` | str, str | Generate with specific backstory |

### Backstory Themes

| Theme | Description |
|-------|-------------|
| `redemption` | Character seeks to make amends |
| `discovery` | Character discovers hidden truth |
| `legacy` | Character carries family legacy |
| `survival` | Character survived catastrophe |

### Example

```python
gen = CharacterGenerator()

# Single character
hero = gen.generate_character("protagonist", complexity=4)
print(hero.name)
print(hero.personality_traits)

# Ensemble (4 characters)
ensemble = gen.generate_ensemble(4)
for char in ensemble:
    print(f"{char.name} - {char.role}")

# With backstory
hero2 = gen.generate_with_backstory("protagonist", "redemption")
print(hero2.background)
```

---

## PlotGenerator

Generates plot structures for various genres.

### Import

```python
from story_toolkit.generators.plot_generator import PlotGenerator

gen = PlotGenerator()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `generate_plot(genre, complexity)` | str, int | Generate complete plot |
| `suggest_twist(current_plot)` | list | Suggest a plot twist |

### Supported Genres

| Genre | Plot Type |
|-------|-----------|
| `fantasy` | Hero's Journey |
| `mystery` | Investigation |
| `romance` | Relationship Development |
| `adventure` | Quest/Expedition |
| `sci_fi` | Discovery/Contact |

### Example

```python
gen = PlotGenerator()

# Generate plot
plot = gen.generate_plot("mystery", complexity=4)

# Show stages
for stage in plot['main_plot']:
    print(f"{stage['stage']}: {stage['description']}")

# Show twists
for twist in plot['twists']:
    print(f"🌀 {twist}")

# Estimated length
print(f"Chapters: {plot['estimated_length']['estimated_chapters']}")
print(f"Words: {plot['estimated_length']['estimated_words']:,}")

# Suggest twist
twist = gen.suggest_twist(plot['main_plot'])
print(f"Suggested twist: {twist}")
```

---

## DialogueGenerator

Generates natural-sounding dialogues between characters.

### Import

```python
from story_toolkit.generators.dialogue_generator import DialogueGenerator

gen = DialogueGenerator()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `generate_dialogue(char1, char2, context, mood, num_lines)` | str, str, str, str, int | Generate dialogue |
| `create_conversation_scene(characters, purpose)` | list, str | Create full scene |
| `generate_monologue(character, topic, mood)` | str, str, str | Generate monologue |

### Dialogue Contexts

| Context | Use For |
|---------|---------|
| `conflict` | Arguments, fights |
| `revelation` | Revealing secrets, plot twists |
| `emotional` | Heartfelt, dramatic moments |
| `romantic` | Love scenes, confessions |
| `mysterious` | Suspense, intrigue |

### Scene Purposes

| Purpose | Setting Example |
|---------|-----------------|
| `confession` | quiet coffee shop at sunset |
| `confrontation` | abandoned warehouse in the rain |
| `romantic` | moonlit garden in spring |
| `mystery` | dimly lit office late at night |
| `reunion` | crowded train station |
| `betrayal` | rooftop overlooking the city |

### Monologue Moods

| Mood | Description |
|------|-------------|
| `reflective` | Thoughtful, introspective |
| `determined` | Resolute, motivated |

### Example

```python
gen = DialogueGenerator()

# Simple dialogue
dialogue = gen.generate_dialogue(
    "Hero", "Villain",
    context="conflict",
    mood="tense"
)
for line in dialogue:
    print(line)

# Full scene
scene = gen.create_conversation_scene(
    [
        {"name": "Elena", "role": "protagonist"},
        {"name": "Victor", "role": "antagonist"}
    ],
    "confrontation"
)
print(f"Setting: {scene['setting']}")
print(f"Atmosphere: {scene['atmosphere']}")

# Monologue
monologue = gen.generate_monologue(
    "Hero",
    "destiny",
    "reflective"
)
for line in monologue:
    print(line)
```

---

## CoherenceChecker

Analyzes story coherence and identifies narrative issues.

### Import

```python
from story_toolkit.nlp.coherence_checker import CoherenceChecker

checker = CoherenceChecker()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `generate_coherence_report(story_data)` | dict | Full coherence report |
| `check_character_consistency(characters)` | list | Check character consistency |
| `check_timeline_coherence(events)` | list | Check timeline |
| `check_plot_holes(elements)` | list | Find plot holes |
| `quick_check(story_data)` | dict | Quick True/False check |
| `get_detailed_issues(story_data)` | dict | Detailed breakdown |

### Report Structure

```python
{
    "overall_score": 0.67,           # 0.0 to 1.0
    "character_consistency": {
        "is_consistent": True,
        "issues": [],
        "suggestions": []
    },
    "timeline": {
        "is_coherent": False,
        "issues": ["Timeline inconsistency..."]
    },
    "plot_holes": [
        "Unresolved plot element: clue_1"
    ],
    "recommendations": [
        "Fix timeline...",
        "Resolve plot elements..."
    ]
}
```

### Example

```python
checker = CoherenceChecker()

# Full report
story_data = {
    "characters": [
        {"stage": 0, "personality": "brave"},
        {"stage": 1, "personality": "cowardly"}
    ],
    "events": [
        {"id": 1, "timestamp": 100},
        {"id": 2, "timestamp": 50}
    ],
    "elements": [
        {"id": "clue_1", "introduced": True, "resolved": False}
    ]
}

report = checker.generate_coherence_report(story_data)
print(f"Score: {report['overall_score']:.0%}")

# Quick check
is_coherent = checker.quick_check(story_data)
print(f"Coherent: {is_coherent}")

# Detailed issues
details = checker.get_detailed_issues(story_data)
print(f"Health: {details['overall_health']:.0%}")
```

---

## TextAnalyzer

Analyzes text characteristics for readability, pacing, and dialogue.

### Import

```python
from story_toolkit.nlp.text_analyzer import TextAnalyzer

analyzer = TextAnalyzer()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `analyze_text(text)` | str | Comprehensive text analysis |
| `analyze_readability(text)` | str | Readability analysis only |
| `analyze_dialogue(dialogue_lines)` | list | Dialogue analysis |
| `analyze_pacing(text, chunk_size)` | str, int | Pacing analysis |

### Reading Levels

| Level | Score Range |
|-------|-------------|
| `easy` | 80-100 |
| `moderate` | 60-79 |
| `challenging` | 40-59 |
| `difficult` | 0-39 |

### Example

```python
analyzer = TextAnalyzer()

# Analyze text
text = "The old house stood on the hill. It had been abandoned for years."
analysis = analyzer.analyze_text(text)
print(f"Words: {analysis['word_count']}")
print(f"Readability: {analysis['readability_score']}")
print(f"Level: {analysis['reading_level']}")

# Readability only
readability = analyzer.analyze_readability(text)
print(f"Avg words/sentence: {readability['avg_words_per_sentence']}")

# Dialogue analysis
dialogue = [
    "Hero: I will stop you!",
    "Villain: You can try!",
    "Hero: For justice!"
]
dialogue_analysis = analyzer.analyze_dialogue(dialogue)
print(f"Lines: {dialogue_analysis['total_lines']}")
print(f"Balance: {dialogue_analysis['dialogue_balance']}")

# Pacing analysis
pacing = analyzer.analyze_pacing(text, chunk_size=10)
print(f"Variance: {pacing['pacing_variance']}")
```

---

## Utility Functions

Helper functions for file operations and data formatting.

### Import

```python
from story_toolkit.utils.helpers import (
    save_story,
    load_story,
    export_to_markdown,
    format_story_stats
)
```

### Functions

| Function | Parameters | Returns | Description |
|----------|------------|---------|-------------|
| `save_story(data, filename)` | dict, str | str | Save story to JSON file |
| `load_story(filename)` | str | dict | Load story from JSON file |
| `export_to_markdown(data, filename)` | dict, str | str | Export story as Markdown |
| `format_story_stats(data)` | dict | str | Format story statistics |

### Example

```python
from story_toolkit.utils.helpers import save_story, load_story, export_to_markdown

# Save story
path = save_story(story_data, "my_story.json")
print(f"Saved: {path}")

# Load story
loaded = load_story("my_story.json")
print(loaded["metadata"]["genre"])

# Export as Markdown
md_path = export_to_markdown(story_data, "my_story.md")
print(f"Markdown saved: {md_path}")

# Format stats
from story_toolkit.utils.helpers import format_story_stats
stats = format_story_stats(story_data)
print(stats)
```

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [Examples](Examples)
- [FAQ](FAQ)
- [Full Documentation (EN)](https://miladrezanezhad.github.io/story-toolkit/eng/api.html)
- [Full Documentation (FA)](https://miladrezanezhad.github.io/story-toolkit/fa-ir/api.html)

---

*For detailed documentation, visit the [API Documentation Page](https://miladrezanezhad.github.io/story-toolkit/eng/api.html).*
