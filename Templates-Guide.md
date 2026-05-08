
# 📋 Templates Guide (v2.2.1)

Complete guide for using pre-built story structures in Story Toolkit.

---

## 📋 Table of Contents

- [What are Templates?](#what-are-templates)
- [Available Templates](#available-templates)
- [Basic Usage](#basic-usage)
- [Template Details](#template-details)
- [Template Management](#template-management)
- [Complete Examples](#complete-examples)
- [Troubleshooting](#troubleshooting)

---

## What are Templates?

Templates are **pre-built story structures** that provide a ready-to-use framework for your story. Each template has a specific number of stages (chapters) designed for a particular genre.

**Benefits:**
- ⚡ Start writing immediately
- 📖 Proven story structures
- 🎯 Genre-specific pacing
- 🔧 Customizable after creation

---

## Available Templates

| Template | Stages | Genre | Description |
|----------|--------|-------|-------------|
| `hero_journey` | 12 | Fantasy/Adventure | Campbell's monomyth |
| `three_act` | 3 | General | Standard 3-act structure |
| `mystery_clues` | 5 | Mystery | Detective story |
| `romance_beat` | 15 | Romance | 15-beat romance |
| `horror_cycle` | 6 | Horror | Classic horror |

---

## Basic Usage

### List Available Templates

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()

# List all templates
templates = toolkit.list_templates()

for t in templates:
    print(f"📋 {t['name']}")
    print(f"   Genre: {t['genre']}")
    print(f"   Stages: {t['stage_count']}")
    print(f"   {t['description'][:60]}...")
    print()
```

**Output:**
```
📋 hero_journey
   Genre: fantasy, adventure
   Stages: 12
   The classic hero's journey structure (Campbell's monomyth)...

📋 three_act
   Genre: general
   Stages: 3
   Standard three-act structure (Setup, Confrontation, Resolution)...

📋 mystery_clues
   Genre: mystery
   Stages: 5
   Classic mystery story structure with clues and suspects...

📋 romance_beat
   Genre: romance
   Stages: 15
   15-beat romance structure based on 'Romancing the Beat'...

📋 horror_cycle
   Genre: horror
   Stages: 6
   Classic horror structure with rising terror...
```

### Create Story from Template

```python
# Create epic fantasy using Hero's Journey
story = toolkit.use_template(
    template_name="hero_journey",
    genre="fantasy",
    theme="redemption"
)

print(f"Story created with {len(story['plot']['main_plot'])} stages")
```

### Get Template Information

```python
# Get detailed info about a template
info = toolkit.get_template_info("hero_journey")

print(f"Name: {info['name']}")
print(f"Genre: {info['genre']}")
print(f"Stages: {info['stage_count']}")
print("\nFirst 3 stages:")
for i, stage in enumerate(info['stages'][:3], 1):
    print(f"  {i}. {stage['name']}")
    print(f"     {stage['description'][:60]}...")
```

**Output:**
```
Name: hero_journey
Genre: fantasy, adventure
Stages: 12

First 3 stages:
  1. The Ordinary World
     The hero's normal life before the adventure begins...
  2. The Call to Adventure
     The hero receives a challenge or quest...
  3. Refusal of the Call
     The hero hesitates or refuses the adventure...
```

---

## Template Details

### 1. Hero's Journey (12 Stages)

Best for: Fantasy, Adventure, Epic tales

| Stage | Name | Description |
|-------|------|-------------|
| 1 | The Ordinary World | Hero's normal life |
| 2 | The Call to Adventure | Hero receives a challenge |
| 3 | Refusal of the Call | Hero hesitates |
| 4 | Meeting the Mentor | Hero meets a wise guide |
| 5 | Crossing the Threshold | Hero commits to adventure |
| 6 | Tests, Allies, Enemies | Hero faces challenges |
| 7 | Approach to the Inmost Cave | Hero prepares for ordeal |
| 8 | The Ordeal | Hero faces greatest fear |
| 9 | The Reward | Hero achieves the goal |
| 10 | The Road Back | Hero begins journey home |
| 11 | The Resurrection | Hero faces final test |
| 12 | Return with the Elixir | Hero returns transformed |

### 2. Three Act Structure (3 Stages)

Best for: General stories, Screenplays

| Stage | Name | Description |
|-------|------|-------------|
| 1 | Act I: Setup | Introduction, inciting incident |
| 2 | Act II: Confrontation | Obstacles, rising action |
| 3 | Act III: Resolution | Climax, denouement |

### 3. Mystery Clues (5 Stages)

Best for: Detective stories, Thrillers

| Stage | Name | Description |
|-------|------|-------------|
| 1 | The Crime | Discovery of crime |
| 2 | The Investigation Begins | Detective starts working |
| 3 | The False Trail | Red herring, wrong suspect |
| 4 | The Breakthrough | Key clue discovered |
| 5 | The Resolution | Truth revealed, culprit caught |

### 4. Romance Beat (15 Stages)

Best for: Romance novels, Love stories

| Stage | Name | Description |
|-------|------|-------------|
| 1 | Setup | Introduce characters |
| 2 | The Meet Cute | First meeting |
| 3 | The Conflict | Obstacle to love |
| 4 | The Bridge | Forced together |
| 5 | The Fun and Games | Romantic development |
| 6 | The Midpoint | Emotional intimacy |
| 7 | The Crisis | Things fall apart |
| 8 | The Dark Moment | Lowest point |
| 9 | The Breakup | Separation |
| 10 | The Longing | Realization of love |
| 11 | The Grand Gesture | Romantic effort |
| 12 | The Climax | Together solve problem |
| 13 | The Declaration | Love confession |
| 14 | The Epilogue | Future together |
| 15 | The Happy Ever After | End of journey |

### 5. Horror Cycle (6 Stages)

Best for: Horror, Thriller, Suspense

| Stage | Name | Description |
|-------|------|-------------|
| 1 | The Calm Before | Normal life introduction |
| 2 | The Inciting Incident | Strange occurrence |
| 3 | The Investigation | Characters investigate |
| 4 | The Terror Rises | Escalating fear |
| 5 | The Confrontation | Facing the evil |
| 6 | The Aftermath | Survivors deal with trauma |

---

## Template Management

### Get Template Names

```python
names = toolkit.get_template_names()
print(f"Available: {', '.join(names)}")
# Output: hero_journey, three_act, mystery_clues, romance_beat, horror_cycle
```

### Customize Template After Creation

```python
# Create from template
story = toolkit.use_template("hero_journey", genre="fantasy")

# Modify stages
stages = story['plot']['main_plot']

# Change stage names or add content
stages[0]['name'] = "The Village of Oakhaven"
stages[0]['content'] = "Detailed description of the village..."

# Add custom characters
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")

# The story now combines template structure with custom content
```

---

## Complete Examples

### Example 1: Epic Fantasy with Hero's Journey

```python
from story_toolkit import StoryToolkit
from story_toolkit.exporters import PDFExporter, ExportConfig, PDFStyle

toolkit = StoryToolkit()

# Create story using Hero's Journey template
story = toolkit.use_template(
    "hero_journey",
    genre="epic_fantasy",
    theme="redemption"
)

# Add custom content to each stage
stages = story['plot']['main_plot']

stage_content = {
    0: "Kai lived in the small village of Oakhaven, helping his father with the farm...",
    1: "A mysterious stranger arrived with an ancient scroll and a warning...",
    2: "'I cannot go,' Kai said, stepping back. 'I am just a farmer...'",
    3: "Lost in the woods, Kai found an old hermit living in a cave...",
    # ... add content for all 12 stages
}

for i in range(len(stages)):
    if i in stage_content:
        stages[i]['content'] = stage_content[i]

# Add characters
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")
hero.add_goal("Save the kingdom")

villain = toolkit.add_character_to_story(story, "Shadow Lord", "antagonist")
villain.add_trait("cunning")

# Export to PDF
config = ExportConfig(title="The Crystal Saga", author="Kai", pdf_style=PDFStyle.PRINT)
exporter = PDFExporter(config)
exporter.export(story, "hero_journey_story.pdf")

print(f"✅ 12-stage story created with {len(stages)} chapters")
```

### Example 2: Mystery Story

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()

# Create mystery story
story = toolkit.use_template("mystery_clues", theme="whodunnit")

stages = story['plot']['main_plot']

# Display the 5-stage structure
for i, stage in enumerate(stages, 1):
    print(f"Stage {i}: {stage['name']}")
    print(f"  {stage['description']}")
    print()

# Add detective character
detective = toolkit.add_character_to_story(story, "Detective Sarah", "protagonist")
detective.add_trait("observant")
detective.add_trait("tenacious")
detective.add_goal("Solve the murder case")

# Add suspects
suspect1 = toolkit.add_character_to_story(story, "Mr. Blackwood", "supporting")
suspect1.add_trait("secretive")

suspect2 = toolkit.add_character_to_story(story, "Ms. White", "supporting")
suspect2.add_trait("nervous")

print("✅ Mystery story structure ready!")
```

### Example 3: Compare All Templates

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()

templates = ["hero_journey", "three_act", "mystery_clues", "romance_beat", "horror_cycle"]

print("📊 Template Comparison")
print("=" * 50)

for name in templates:
    info = toolkit.get_template_info(name)
    print(f"\n📋 {name}")
    print(f"   Stages: {info['stage_count']}")
    print(f"   Genre: {info['genre']}")
    print(f"   First stage: {info['stages'][0]['name']}")
    print(f"   Last stage: {info['stages'][-1]['name']}")
```

### Example 4: Romance Novel

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()

# Create romance story (15 beats)
story = toolkit.use_template("romance_beat", genre="contemporary_romance", theme="second_chance")

stages = story['plot']['main_plot']

print("📖 Romance Novel Structure (15 Beats)")
print("=" * 50)

for i, stage in enumerate(stages, 1):
    print(f"{i:2d}. {stage['name']}")
    print(f"     {stage['description'][:60]}...")
    print()

# Add characters
heroine = toolkit.add_character_to_story(story, "Emma", "protagonist")
heroine.add_trait("independent")
heroine.add_trait("passionate")

hero = toolkit.add_character_to_story(story, "James", "supporting")
hero.add_trait("charming")
hero.add_trait("caring")

heroine.add_relationship("James", "friend", strength=7)

print(f"✅ 15-beat romance structure ready!")
print(f"   Total stages: {len(stages)}")
```

---

## Troubleshooting

### Issue: Template not found

```python
# Check available templates first
templates = toolkit.list_templates()
available = [t['name'] for t in templates]
print(f"Available: {available}")

# Then use correct name
story = toolkit.use_template("hero_journey")  # Correct
# story = toolkit.use_template("hero")  # Wrong - will raise error
```

### Issue: Need to modify template stage names

```python
story = toolkit.use_template("three_act")

# Modify stage names
stages = story['plot']['main_plot']
stages[0]['name'] = "The Setup"
stages[1]['name'] = "The Conflict"
stages[2]['name'] = "The Resolution"
```

### Issue: Add content to all stages

```python
story = toolkit.use_template("hero_journey")

for stage in story['plot']['main_plot']:
    if not stage.get('content'):
        stage['content'] = f"This is the {stage['name']} stage. Write your story here..."
```

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [Export Guide](Export-Guide)
- [Memory Guide](Memory-Guide)
- [API Reference](API-Reference)

---

*Start writing instantly with pre-built story structures! 📚*
