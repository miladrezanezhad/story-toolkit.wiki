
# 📖 API Reference

Complete reference for all classes, methods, and parameters in Story Development Toolkit v2.0.0.

---

## 📋 Table of Contents

- [StoryToolkit](#storytoolkit) — Main interface
- [LLM Layer](#llm-layer) — **NEW** Optional AI integration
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

toolkit = StoryToolkit()                 # Basic (v1 compatible)
toolkit = StoryToolkit(llm_backend=llm)  # With LLM support (v2)
```

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `engine` | StoryEngine | Core story engine |
| `character_gen` | CharacterGenerator | Character generator |
| `plot_gen` | PlotGenerator | Plot generator |
| `dialogue_gen` | DialogueGenerator | Dialogue generator |
| `coherence_checker` | CoherenceChecker | Coherence analyzer |
| `text_analyzer` | TextAnalyzer | Text analysis tool |

### Methods

| Method | Description | New in v2 |
|--------|-------------|-----------|
| `create_story(genre, theme, complexity=3)` | Create a new story framework | — |
| `add_character_to_story(story, name, role)` | Add a character to a story | — |
| `check_story_coherence(story_data)` | Check story coherence | — |
| `generate_full_story(genre, theme, num_characters=3, use_advanced_dialogue=False)` | Generate a complete story automatically | ✅ |
| `export_story(story, format="json", filename=None)` | Export story to file | — |
| `get_llm_status()` | Get LLM backend status | ✅ |
| `generate_advanced_dialogue(speaker, listener, context, style, num_lines)` | Generate dialogue using LLM | ✅ |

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

# With LLM (v2)
from story_toolkit.llm import LLMFactory, LLMProvider
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit_ai = StoryToolkit(llm_backend=llm)
print(toolkit_ai.get_llm_status())  # {'available': True, 'provider': 'mock'}
```

---

## LLM Layer (NEW in v2.0.0)

Optional integration with Large Language Models for advanced dialogue generation.

### Import

```python
from story_toolkit.llm import LLMFactory, LLMProvider, LLMConfig
```

### LLMProvider Enum

| Provider | Value | Description |
|----------|-------|-------------|
| `OPENAI` | "openai" | OpenAI GPT models (GPT-4, GPT-3.5) |
| `ANTHROPIC` | "anthropic" | Anthropic Claude models |
| `LOCAL` | "local" | Local models (Ollama, llama.cpp) |
| `MOCK` | "mock" | Mock backend for testing |

### LLMConfig Class

```python
@dataclass
class LLMConfig:
    provider: LLMProvider
    model: str = "gpt-3.5-turbo"
    temperature: float = 0.7
    max_tokens: int = 1000
    api_key: Optional[str] = None
    base_url: Optional[str] = None
    timeout: int = 60
    retry_count: int = 3
    local_model_path: Optional[str] = None
    enable_cache: bool = True
    cache_ttl: int = 3600
```

### LLMFactory Methods

| Method | Description |
|--------|-------------|
| `create_backend(provider, api_key, model, temperature, ...)` | Create an LLM backend |
| `create_from_env()` | Create from environment variables |

### Example

```python
from story_toolkit.llm import LLMFactory, LLMProvider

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

# From environment
llm = LLMFactory.create_from_env()
```

### BaseLLMBackend Methods

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `generate(prompt)` | str | str | Generate text from prompt |
| `generate_dialogue(speaker, listener, context, style, num_lines)` | str, str, str, str, int | List[str] | Generate advanced dialogue |

---

## StoryEngine

Core story creation and management engine. (Unchanged from v1)

### Import

```python
from story_toolkit.core.story_engine import StoryEngine

engine = StoryEngine()
```

### Methods

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `create_story_outline(genre, theme)` | str, str | dict | Create five-act story outline |
| `add_chapter(title, content=None)` | str, dict | dict | Add a new chapter |
| `get_story_progress()` | — | dict | Get progress statistics |
| `set_story_metadata(title, author, description)` | str, str, str | None | Update story metadata |
| `validate_structure()` | — | list | Validate and return issues |

---

## Character

Character creation and management. (Unchanged from v1)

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
| `add_conflict(conflict_type)` | str | Create conflict |
| `get_character_arc()` | — | Get character arc |
| `advance_arc()` | — | Advance arc stage |
| `get_strengths_weaknesses()` | — | Get summary |
| `to_dict()` | — | Convert to dictionary |

---

## Plot

Plot structure management. (Unchanged from v1)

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
| `connect_plot_points(point1_id, point2_id)` | str, str | Connect two points |
| `get_plot_summary()` | — | Get statistics |
| `get_plot_timeline()` | — | Get timeline |
| `validate_plot()` | — | Validate and return issues |

---

## WorldBuilder

World building system. (Unchanged from v1)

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
| `connect_locations(location1, location2)` | str, str | Connect locations |
| `add_rule(category, rule)` | str, str | Add world rule |
| `add_culture(name, description, customs)` | str, str, list | Add culture |
| `add_faction(name, description, goals)` | str, str, list | Add faction |
| `generate_world(genre)` | str | Auto-generate template |
| `get_world_summary()` | — | Get statistics |

---

## CharacterGenerator

Random character generator. (Unchanged from v1)

### Import

```python
from story_toolkit.generators.character_generator import CharacterGenerator

gen = CharacterGenerator()
```

### Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `generate_character(role, complexity)` | str, int | Generate random character |
| `generate_ensemble(num)` | int | Generate balanced ensemble |
| `generate_with_backstory(role, theme)` | str, str | Generate with backstory |

---

## PlotGenerator

Plot structure generator. (Unchanged from v1)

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

---

## DialogueGenerator (Updated for v2)

Generates natural-sounding dialogues with optional LLM support.

### Import

```python
from story_toolkit.generators.dialogue_generator import DialogueGenerator

gen = DialogueGenerator()                       # Template-based (v1)
gen = DialogueGenerator(llm_backend=llm)        # With LLM (v2)
```

### New Attributes (v2)

| Attribute | Type | Description |
|-----------|------|-------------|
| `use_llm` | bool | Whether LLM is available |
| `llm_backend` | BaseLLMBackend | The configured LLM backend |

### Methods

| Method | Parameters | Description | New |
|--------|------------|-------------|-----|
| `generate_dialogue(char1, char2, context, mood, num_lines, use_advanced, style)` | str, str, str, str, int, bool, str | Generate dialogue | ✅ |
| `create_conversation_scene(characters, purpose, use_advanced)` | list, str, bool | Create full scene | ✅ |
| `generate_monologue(character, topic, mood, use_advanced)` | str, str, str, bool | Generate monologue | ✅ |
| `has_llm()` | — | Check if LLM is available | ✅ |
| `get_llm_info()` | — | Get LLM information | ✅ |

### Dialogue Contexts (unchanged)

| Context | Use For |
|---------|---------|
| `conflict` | Arguments, fights |
| `revelation` | Revealing secrets |
| `emotional` | Heartfelt moments |
| `romantic` | Love scenes |
| `mysterious` | Suspense, intrigue |

### Dialogue Styles (NEW in v2)

| Style | Description |
|-------|-------------|
| `natural` | Everyday conversation |
| `dramatic` | Intense, emotional scenes |
| `poetic` | Beautiful, lyrical language |
| `humorous` | Funny, witty exchanges |

### Example

```python
gen = DialogueGenerator()

# Basic dialogue (v1 style)
dialogue = gen.generate_dialogue("Hero", "Villain", context="conflict")

# Advanced dialogue with LLM (v2)
from story_toolkit.llm import LLMFactory, LLMProvider

llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)
gen = DialogueGenerator(llm_backend=llm)

advanced = gen.generate_dialogue(
    "Hero", "Villain",
    context="final_battle",
    use_advanced=True,
    style="dramatic",
    num_lines=8
)

# Check LLM status
print(gen.has_llm())      # True
print(gen.get_llm_info()) # {'available': True, 'provider': 'mock'}
```

---

## CoherenceChecker (Unchanged)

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

## TextAnalyzer (Unchanged)

```python
from story_toolkit.nlp.text_analyzer import TextAnalyzer

analyzer = TextAnalyzer()
analysis = analyzer.analyze_text("The old house stood on the hill.")
print(f"Readability: {analysis['readability_score']}")
```

---

## Utility Functions (Unchanged)

```python
from story_toolkit.utils.helpers import save_story, load_story, export_to_markdown

save_story(story_data, "my_story.json")
loaded = load_story("my_story.json")
export_to_markdown(story_data, "my_story.md")
```

---

## Summary of v2.0.0 Additions

| Component | New Features |
|-----------|--------------|
| **StoryToolkit** | `get_llm_status()`, `generate_advanced_dialogue()`, `llm_backend` parameter |
| **LLM Layer** | `LLMFactory`, `LLMProvider`, `BaseLLMBackend` with 4 backends |
| **DialogueGenerator** | `use_advanced`, `style`, `num_lines`, `has_llm()`, `get_llm_info()` |
| **generate_full_story** | `use_advanced_dialogue` parameter |

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [LLM Integration](LLM-Integration) (NEW)
- [Examples](Examples)
- [FAQ](FAQ)
- [Full Documentation (EN)](https://miladrezanezhad.github.io/story-toolkit/eng/api.html)
- [Full Documentation (FA)](https://miladrezanezhad.github.io/story-toolkit/fa-ir/api.html)

---

*For detailed documentation, visit the [API Documentation Page](https://miladrezanezhad.github.io/story-toolkit/eng/api.html).*
