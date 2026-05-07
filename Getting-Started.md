
# 🚀 Getting Started

Build your first story with Story Development Toolkit in 5 minutes.

---

## 🎯 Overview

This guide walks you through creating a complete story with characters, dialogue, and coherence checking. **NEW in v2.0.0:** Optional AI-powered dialogue generation!

---

## 📋 Prerequisites

- [Installation](Installation) completed
- Python 3.11 or higher
- Basic Python knowledge

---

## Step 1: Import the Library

```python
from story_toolkit import StoryToolkit

# Create a toolkit instance
toolkit = StoryToolkit()
```

The `StoryToolkit` class gives you access to all features in one place.

---

## Step 2: Create a Story

```python
# Create a fantasy story with the theme of courage
story = toolkit.create_story(
    genre="fantasy",
    theme="courage",
    complexity=4
)

print(story["metadata"]["genre"])      # "fantasy"
print(story["metadata"]["theme"])      # "courage"
print(story["metadata"]["complexity"]) # 4
```

### Available Genres

| Genre | Description |
|-------|-------------|
| `fantasy` | Magic, kingdoms, mythical creatures |
| `mystery` | Crime, investigation, suspense |
| `romance` | Love, relationships, drama |
| `adventure` | Exploration, quests, treasure |
| `sci_fi` | Technology, space, future |

### Complexity Levels

| Level | Description |
|-------|-------------|
| 1-2 | Simple story, fewer elements |
| 3 | Balanced complexity (default) |
| 4-5 | Rich story with many elements |

---

## Step 3: Add Characters

```python
# Add a hero
hero = toolkit.add_character_to_story(
    story,
    "Kai",
    "protagonist"
)

# Develop the hero's personality
hero.add_trait("brave")          # شجاع
hero.add_trait("determined")     # مصمم
hero.add_trait("compassionate")  # دلسوز

# Add hero's goals
hero.add_goal("Save the kingdom")
hero.add_goal("Find the ancient artifact")

# Add hero's skills
hero.add_skill("sword_mastery")
hero.add_skill("stealth")
hero.add_skill("diplomacy")

# Add hero's weaknesses
hero.add_weakness("overconfidence")
hero.add_weakness("impatience")

# Add hero's fears
hero.add_fear("failure")
hero.add_fear("darkness")
```

```python
# Add a villain
villain = toolkit.add_character_to_story(
    story,
    "Morgan",
    "antagonist"
)

villain.add_trait("manipulative")
villain.add_trait("charismatic")
villain.add_trait("ruthless")
villain.add_goal("Control the kingdom")
villain.add_skill("strategic_planning")
```

```python
# Add a mentor
mentor = toolkit.add_character_to_story(
    story,
    "Master Yuki",
    "mentor"
)

mentor.add_trait("wise")
mentor.add_trait("mysterious")
mentor.add_trait("protective")
```

### Available Roles

| Role | Description |
|------|-------------|
| `protagonist` | Main hero of the story |
| `antagonist` | Main villain or obstacle |
| `supporting` | Side character, ally |
| `mentor` | Guide, teacher, wise figure |

---

## Step 4: Create Relationships

```python
# Hero and Villain are enemies
hero.add_relationship("Morgan", "enemy", strength=9)

# Hero and Mentor
hero.add_relationship("Master Yuki", "mentor", strength=10)

# Hero's character arc stage
print(hero.arc_stage)  # "initial"

# Advance the arc
hero.advance_arc()
print(hero.arc_stage)  # "challenged"
```

### Relationship Types

| Type | Description |
|------|-------------|
| `friend` | Friendly relationship |
| `enemy` | Hostile relationship |
| `family` | Family bond |
| `mentor` | Teacher-student |
| `ally` | Alliance |
| `rival` | Competitive |

---

## Step 5: Generate Dialogue

### Basic Dialogue (Template-based)

```python
# Generate a conflict scene
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Kai",
    "Morgan",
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

### Advanced Dialogue with AI (NEW in v2.0.0)

```python
from story_toolkit.llm import LLMFactory, LLMProvider

# Create LLM backend (Mock for testing, no API key)
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)

# Create toolkit with LLM capabilities
toolkit_ai = StoryToolkit(llm_backend=llm)

# Generate advanced dialogue
advanced_dialogue = toolkit_ai.dialogue_gen.generate_dialogue(
    "Kai", "Morgan",
    context="final_battle",
    use_advanced=True,   # Enable AI
    style="dramatic",    # natural, dramatic, poetic, humorous
    num_lines=8
)

for line in advanced_dialogue:
    print(line)
```

**Output (Mock backend example):**
```
Kai: I can't believe what you've done!
Morgan: You left me no choice, Kai.
Kai: There's always a choice. You chose wrong.
Morgan: We'll see who was wrong in the end.
Kai: This isn't over.
Morgan: You're right about that.
Kai: Next time, you won't be so lucky.
Morgan: We'll see about that.
```

### Dialogue Contexts

| Context | Use For |
|---------|---------|
| `conflict` | Arguments, fights |
| `revelation` | Revealing secrets |
| `emotional` | Heartfelt moments |
| `romantic` | Love scenes |
| `mysterious` | Suspense, intrigue |

### Dialogue Styles (NEW in v2.0.0)

| Style | Description |
|-------|-------------|
| `natural` | Everyday conversation |
| `dramatic` | Intense, emotional scenes |
| `poetic` | Beautiful, lyrical language |
| `humorous` | Funny, witty exchanges |

---

## Step 6: Build a World

```python
from story_toolkit.core.world_builder import WorldBuilder

world = WorldBuilder()

# Create world
world.create_world("Eldoria", "fantasy")

# Add locations
world.add_location("Crystal City", "Ancient metropolis", "city")
world.add_location("Shadow Forest", "Mysterious dark forest", "forest")
world.add_location("Thunder Mountains", "Storm-peaked mountains", "mountains")

# Connect locations
world.connect_locations("Crystal City", "Shadow Forest")
world.connect_locations("Shadow Forest", "Thunder Mountains")

# Add world rules
world.add_rule("physical", "Magic flows through crystal veins")
world.add_rule("magical", "Only eclipse-born can wield magic")
world.add_rule("social", "The Council of Seven governs all")

# Add a faction
world.add_faction(
    "Shadow Guild",
    "Secret underground organization",
    goals=["Control magic", "Overthrow council"]
)

# World summary
summary = world.get_world_summary()
print(f"Locations: {summary['total_locations']}")
print(f"Factions: {summary['total_factions']}")
print(f"Rules: {summary['rules_count']}")
```

---

## Step 7: Check Story Coherence

```python
# Check story coherence
report = toolkit.check_story_coherence(story)

# Display overall score
print(f"Coherence Score: {report['overall_score']:.0%}")

# Check for plot holes
if report['plot_holes']:
    print("\n⚠️ Plot Holes:")
    for hole in report['plot_holes']:
        print(f"  - {hole}")

# Show recommendations
if report['recommendations']:
    print("\n💡 Recommendations:")
    for rec in report['recommendations']:
        print(f"  - {rec}")
```

---

## Step 8: Check LLM Status (NEW in v2.0.0)

```python
# Check if LLM is configured
status = toolkit_ai.get_llm_status()
print(f"LLM Available: {status['available']}")
print(f"Provider: {status.get('provider', 'None')}")

# Check DialogueGenerator LLM status
if toolkit_ai.dialogue_gen.has_llm():
    info = toolkit_ai.dialogue_gen.get_llm_info()
    print(f"Using {info['provider']} - {info['model']}")
```

---

## Step 9: Save Your Story

```python
# Save as JSON
toolkit.export_story(story, format="json", filename="my_fantasy_story")

# Export as Markdown (great for GitHub)
toolkit.export_story(story, format="markdown", filename="my_fantasy_story")

# Or use utility functions
from story_toolkit.utils.helpers import save_story, export_to_markdown

save_story(story, "my_story.json")
export_to_markdown(story, "my_story.md")

print("✅ Story saved successfully!")
```

---

## 🎯 Complete Code (Basic)

Here's everything together in one script:

```python
from story_toolkit import StoryToolkit
from story_toolkit.utils.helpers import save_story

# 1. Create instance
toolkit = StoryToolkit()

# 2. Create story
story = toolkit.create_story("fantasy", "courage", complexity=4)

# 3. Add characters
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")
hero.add_goal("Save the kingdom")

villain = toolkit.add_character_to_story(story, "Morgan", "antagonist")
villain.add_trait("manipulative")

# 4. Create relationship
hero.add_relationship("Morgan", "enemy", strength=9)

# 5. Generate dialogue
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Kai", "Morgan", context="conflict"
)
for line in dialogue:
    print(line)

# 6. Check coherence
report = toolkit.check_story_coherence(story)
print(f"\n✅ Coherence Score: {report['overall_score']:.0%}")

# 7. Save story
save_story(story, "my_story.json")
print("📁 Story saved to my_story.json")
```

---

## 🤖 Complete Code with AI (NEW)

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider
from story_toolkit.utils.helpers import save_story

# 1. Create LLM backend (Mock for testing)
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)

# 2. Create toolkit with LLM
toolkit = StoryToolkit(llm_backend=llm)

# 3. Create story
story = toolkit.create_story("fantasy", "courage", complexity=4)

# 4. Add characters
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")
hero.add_goal("Save the kingdom")

villain = toolkit.add_character_to_story(story, "Morgan", "antagonist")
villain.add_trait("cunning")

# 5. Generate advanced dialogue with AI
advanced_dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Kai", "Morgan",
    context="final_battle",
    use_advanced=True,
    style="dramatic",
    num_lines=8
)

for line in advanced_dialogue:
    print(line)

# 6. Check LLM status
print(f"\n🤖 LLM Status: {toolkit.get_llm_status()}")

# 7. Save story
save_story(story, "my_story_with_ai.json")
print("📁 Story saved!")
```

---

## 🎮 Run Examples

Explore more examples included with the toolkit:

```bash
# Simple example
python -m examples.simple_example

# Complete demo
python -m examples.example

# Advanced features (with LLM)
python -m examples.advanced_example
```

---

## 📖 Next Steps

Now that you've created your first story:

1. Read the [API Reference](API-Reference) for detailed documentation
2. Check out [LLM Integration](LLM-Integration) for AI features
3. See more [Examples](Examples)
4. Explore the [FAQ](FAQ) for common questions

---

## 🔗 Related Pages

- [Installation](Installation)
- [LLM Integration](LLM-Integration) (NEW)
- [API Reference](API-Reference)
- [Examples](Examples)
- [FAQ](FAQ)

---

*Happy writing! ✍️*
