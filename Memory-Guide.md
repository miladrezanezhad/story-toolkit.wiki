
# 💾 Memory Guide (v2.1.0)

Complete guide for using SQLite database to permanently store your stories.

---

## 📋 Table of Contents

- [What is Memory Layer?](#what-is-memory-layer)
- [Installation](#installation)
- [Basic Usage](#basic-usage)
- [Timeline Events](#timeline-events)
- [Managing Stories](#managing-stories)
- [Character Storage](#character-storage)
- [Search & Consistency](#search--consistency)
- [Complete Examples](#complete-examples)
- [Troubleshooting](#troubleshooting)

---

## What is Memory Layer?

Memory layer allows you to:
- 💾 **Save stories permanently** to a SQLite database
- 📅 **Track timeline events** (what happened in each chapter)
- 🔍 **Search** through story events
- ✅ **Check consistency** of your story
- 📂 **Load stories** even after closing Python

**No additional installation needed!** SQLite is built into Python.

---

## Basic Usage

### Enable Memory

```python
from story_toolkit import StoryToolkit

# Create toolkit with SQLite memory
toolkit = StoryToolkit(memory_backend="sqlite", db_path="my_stories.db")

# Create story and save automatically
story = toolkit.create_story(
    genre="fantasy",
    theme="courage",
    name="My Epic Story",
    save_to_memory=True
)

print(f"Story saved with ID: {story['metadata']['memory_id']}")
```

### Database File Location

| Parameter | Default | Description |
|-----------|---------|-------------|
| `db_path` | `"stories.db"` | Name of SQLite database file |

The database file is created in your current working directory.

---

## Timeline Events

### Add Events to Timeline

```python
# Add events to track what happens in your story
toolkit.add_event(
    chapter=1,
    description="Kai discovers the ancient map in his grandfather's attic",
    event_type="plot",
    importance=9
)

toolkit.add_event(
    chapter=2,
    description="The Dark Lord attacks the village",
    event_type="conflict",
    importance=10
)

toolkit.add_event(
    chapter=3,
    description="Kai meets the mysterious mentor",
    event_type="character_development",
    importance=7
)
```

### Event Types

| Type | Description | Use Case |
|------|-------------|----------|
| `plot` | Plot development | Major story events |
| `dialogue` | Important dialogue | Key conversations |
| `character_development` | Character growth | Arc progression |
| `conflict` | Fight/argument | Tension scenes |
| `revelation` | Secret revealed | Plot twists |
| `resolution` | Problem solved | Endings |
| `general` | Generic event | Other events |

### View Timeline

```python
# Get timeline of current story
timeline = toolkit.get_timeline()

print("📅 Story Timeline:")
for event in timeline:
    stars = "⭐" * event.importance + "☆" * (10 - event.importance)
    print(f"  Ch.{event.chapter:2d} [{stars}] {event.description}")
```

**Output:**
```
📅 Story Timeline:
  Ch. 1 [⭐⭐⭐⭐⭐⭐⭐⭐⭐☆] Kai discovers the ancient map
  Ch. 2 [⭐⭐⭐⭐⭐⭐⭐⭐⭐⭐] The Dark Lord attacks the village
  Ch. 3 [⭐⭐⭐⭐⭐⭐⭐☆☆☆] Kai meets the mysterious mentor
```

### Importance Levels

| Level | Value | Meaning |
|-------|-------|---------|
| 1-2 | Trivial | Minor details |
| 3-4 | Low | Small events |
| 5-6 | Medium | Important but not critical |
| 7-8 | High | Major events |
| 9-10 | Critical | Key plot points |

---

## Managing Stories

### List All Stories

```python
# List all stored stories
stories = toolkit.list_stored_stories()

for story_info in stories:
    print(f"📖 {story_info.name} (ID: {story_info.id})")
    print(f"   Genre: {story_info.genre} | Theme: {story_info.theme}")
    print(f"   Created: {story_info.created_at.strftime('%Y-%m-%d %H:%M')}")
    print()
```

**Output:**
```
📖 My Epic Story (ID: a1b2c3d4)
   Genre: fantasy | Theme: courage
   Created: 2026-05-08 14:30

📖 Mystery Case (ID: e5f6g7h8)
   Genre: mystery | Theme: justice
   Created: 2026-05-08 15:45
```

### Load a Story

```python
# Load a story by its ID
story_id = "a1b2c3d4"  # From list_stored_stories()
loaded_story = toolkit.load_story_from_memory(story_id)

print(f"✅ Loaded: {loaded_story['metadata']['name']}")
print(f"📖 Genre: {loaded_story['metadata']['genre']}")
print(f"❤️ Theme: {loaded_story['metadata']['theme']}")
```

### Delete a Story

```python
from story_toolkit.memory import MemoryManager

manager = MemoryManager("my_stories.db")
manager.delete_story("a1b2c3d4")
manager.close()
```

---

## Character Storage

### Save Characters to Memory

```python
# When adding characters to a story saved in memory
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")
hero.add_goal("Save the kingdom")

# Character is automatically saved to database
```

### Load Characters from Memory

```python
# When loading a story, characters are automatically loaded
loaded_story = toolkit.load_story_from_memory(story_id)

# Characters are already in the story
for char in loaded_story["characters"]:
    print(f"👤 {char.name} ({char.role})")
    if char.traits:
        print(f"   Traits: {', '.join(char.traits)}")
```

---

## Search & Consistency

### Search Events

```python
from story_toolkit.memory import MemoryManager

manager = MemoryManager("my_stories.db")

# Search for events containing "map"
results = manager.search(story_id, "map")

for event in results:
    print(f"Found: {event.description}")
```

### Check Story Consistency

```python
# Check for inconsistencies (timeline issues, character arc problems)
issues = manager.check_consistency(story_id)

if issues:
    print("⚠️ Issues found:")
    for issue in issues:
        print(f"  - {issue}")
else:
    print("✅ Story is consistent!")
```

### Get Story Statistics

```python
stats = manager.get_stats(story_id)
print(f"Total events: {stats.get('total_events', 0)}")
print(f"Total characters: {stats.get('total_characters', 0)}")
print(f"Total locations: {stats.get('total_locations', 0)}")
```

---

## Complete Examples

### Example 1: Complete Workflow

```python
from story_toolkit import StoryToolkit

# 1. Enable memory
toolkit = StoryToolkit(memory_backend="sqlite", db_path="my_stories.db")

# 2. Create story with auto-save
story = toolkit.create_story(
    genre="fantasy",
    theme="courage",
    name="The Crystal Saga",
    save_to_memory=True
)

# 3. Add characters
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")
hero.add_trait("brave")
hero.add_goal("Save the kingdom")

villain = toolkit.add_character_to_story(story, "Shadow Lord", "antagonist")
villain.add_trait("cunning")

# 4. Add events to timeline
toolkit.add_event(1, "Kai finds the ancient map", "plot", 9)
toolkit.add_event(2, "Shadow Lord attacks village", "conflict", 10)
toolkit.add_event(3, "Kai meets the mysterious mentor", "character_development", 7)

# 5. View timeline
print("\n📅 Timeline:")
for event in toolkit.get_timeline():
    print(f"  Ch.{event.chapter}: {event.description}")

# 6. List all stories
print("\n📚 Stored stories:")
for s in toolkit.list_stored_stories():
    print(f"  {s.name} (ID: {s.id})")

# 7. Close connection
toolkit.close_memory()
```

### Example 2: Load and Continue Story

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit(memory_backend="sqlite", db_path="my_stories.db")

# List stories
stories = toolkit.list_stored_stories()
for s in stories:
    print(f"{s.id}: {s.name}")

# Load a story
story_id = input("Enter story ID: ")
story = toolkit.load_story_from_memory(story_id)

# Continue the story
print(f"\nContinuing: {story['metadata']['name']}")

# Add more events
toolkit.add_event(4, "Training montage begins", "character_development", 6)
toolkit.add_event(5, "Final battle approaches", "plot", 10)

# View updated timeline
print("\n📅 Updated timeline:")
for event in toolkit.get_timeline():
    print(f"  Ch.{event.chapter}: {event.description}")

toolkit.close_memory()
```

### Example 3: Search and Analyze

```python
from story_toolkit import StoryToolkit
from story_toolkit.memory import MemoryManager

toolkit = StoryToolkit(memory_backend="sqlite", db_path="my_stories.db")
story_id = toolkit._current_story_id

manager = MemoryManager("my_stories.db")

# Search for keyword
keyword = "map"
results = manager.search(story_id, keyword)
print(f"Found {len(results)} events containing '{keyword}':")
for event in results:
    print(f"  - Chapter {event.chapter}: {event.description}")

# Check consistency
issues = manager.check_consistency(story_id)
if issues:
    print("\n⚠️ Issues to fix:")
    for issue in issues:
        print(f"  - {issue['description']}")
else:
    print("\n✅ Story is consistent!")

# Get statistics
stats = manager.get_stats(story_id)
print(f"\n📊 Story Stats:")
print(f"  Events: {stats['total_events']}")
print(f"  Characters: {stats['total_characters']}")
print(f"  Avg importance: {stats.get('avg_importance', 0):.1f}")

manager.close()
toolkit.close_memory()
```

---

## Troubleshooting

### Issue: "No story is currently active in memory"

You need to create or load a story first:

```python
# Create with save_to_memory=True
story = toolkit.create_story("fantasy", "courage", save_to_memory=True)

# OR load existing
story = toolkit.load_story_from_memory(story_id)
```

### Issue: Database file not found

```python
# Check if file exists
import os
print(os.path.exists("stories.db"))
```

### Issue: Duplicate characters

Characters are checked by name before saving. If you add the same character twice:

```python
# First time - saves to database
hero = toolkit.add_character_to_story(story, "Kai", "protagonist")

# Second time - skips duplicate
hero2 = toolkit.add_character_to_story(story, "Kai", "protagonist")
# Output: ⚠️ Character 'Kai' already exists, skipping duplicate
```

### Issue: Close connection properly

Always close memory connection when done:

```python
toolkit.close_memory()
```

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [API Reference](API-Reference)
- [Examples](Examples)
- [FAQ](FAQ)

---

*SQLite database is built into Python — no extra installation needed!*
