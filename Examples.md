
# 💡 Examples

Practical code examples for common use cases with Story Development Toolkit v2.0.0.

---

## 📋 Table of Contents

- [Simple Story](#simple-story)
- [Fantasy Story](#fantasy-story)
- [Mystery Story](#mystery-story)
- [Romance Story](#romance-story)
- [Sci-Fi Story](#sci-fi-story)
- [Adventure Story](#adventure-story)
- [World Building](#world-building-example)
- [Character Ensemble](#character-ensemble)
- [Dialogue Scene](#dialogue-scene)
- [Coherence Check](#coherence-check)
- **[NEW] Advanced Dialogue with AI** — v2.0.0 feature
- **[NEW] LLM Integration** — v2.0.0 feature

---

## Simple Story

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

**Output:**
```
Jack Stone: I can't believe you would do this!
Black Morgan: You left me no choice.
Jack Stone: There's always a choice. You just chose wrong.
Coherence: 100%
```

---

## Fantasy Story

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

## Mystery Story

Build a detective mystery with suspects and clues.

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()

# Create mystery story
story = toolkit.create_story(genre="mystery", theme="justice", complexity=5)

# Detective (protagonist)
detective = toolkit.add_character_to_story(story, "Detective Sarah", "protagonist")
detective.add_trait("observant")
detective.add_trait("tenacious")
detective.add_skill("deduction")
detective.add_skill("forensics")
detective.add_goal("Solve the murder case")

# Suspect 1
suspect1 = toolkit.add_character_to_story(story, "Mr. Blackwood", "antagonist")
suspect1.add_trait("secretive")
suspect1.add_trait("wealthy")
suspect1.add_relationship("Detective Sarah", "suspect", strength=6)

# Suspect 2
suspect2 = toolkit.add_character_to_story(story, "Ms. White", "supporting")
suspect2.add_trait("nervous")
suspect2.add_trait("helpful")

# Generate interrogation dialogue
interrogation = toolkit.dialogue_gen.generate_dialogue(
    "Detective Sarah", "Mr. Blackwood",
    context="revelation",
    mood="tense"
)

print("🎭 Interrogation Scene:")
for line in interrogation:
    print(f"  {line}")

# Create full scene
scene = toolkit.dialogue_gen.create_conversation_scene(
    [
        {"name": "Detective Sarah", "role": "protagonist"},
        {"name": "Mr. Blackwood", "role": "antagonist"}
    ],
    "confrontation"
)

print(f"\n📍 Setting: {scene['setting']}")
print(f"🌡️ Atmosphere: {scene['atmosphere']}")

# Save
toolkit.export_story(story, format="markdown", filename="mystery_case")
```

---

## Romance Story

Create a romantic story with emotional dialogue.

```python
from story_toolkit import StoryToolkit

toolkit = StoryToolkit()

# Create romance story
story = toolkit.create_story(genre="romance", theme="love", complexity=3)

# Main characters
hero = toolkit.add_character_to_story(story, "Emma", "protagonist")
hero.add_trait("passionate")
hero.add_trait("independent")
hero.add_goal("Find true love")

love_interest = toolkit.add_character_to_story(story, "James", "supporting")
love_interest.add_trait("charming")
love_interest.add_trait("caring")

# Create relationship
hero.add_relationship("James", "friend", strength=7)

# Romantic dialogue
romantic_scene = toolkit.dialogue_gen.generate_dialogue(
    "Emma", "James",
    context="romantic",
    mood="tender"
)

print("💕 Romantic Scene:")
for line in romantic_scene:
    print(f"  {line}")

# Emotional dialogue
emotional_scene = toolkit.dialogue_gen.generate_dialogue(
    "Emma", "James",
    context="emotional",
    mood="vulnerable"
)

print("\n🥺 Emotional Scene:")
for line in emotional_scene:
    print(f"  {line}")

# Save
toolkit.export_story(story, format="json", filename="romance_story")
```

---

## Sci-Fi Story

Build a science fiction story with world building.

```python
from story_toolkit import StoryToolkit
from story_toolkit.core.world_builder import WorldBuilder

toolkit = StoryToolkit()

# Create sci-fi story
story = toolkit.create_story(genre="sci_fi", theme="identity", complexity=5)

# Build world
world = WorldBuilder()
world.create_world("Nova Prime", "sci_fi")

world.add_location("Space Station Alpha", "Orbital research facility", "city")
world.add_location("Mars Colony", "First human settlement on Mars", "city")
world.add_location("The Void", "Unexplored deep space region", "wasteland")

world.add_rule("technological", "FTL travel possible via quantum gates")
world.add_rule("technological", "AI entities have basic rights")
world.add_rule("social", "United Earth Federation governs all colonies")

world.add_faction(
    "The Resistance",
    "Mars colonists seeking independence",
    goals=["mars_independence", "control_quantum_gates"]
)

# Characters
captain = toolkit.add_character_to_story(story, "Captain Nova", "protagonist")
captain.add_trait("brave")
captain.add_trait("conflicted")
captain.add_skill("space_navigation")
captain.add_goal("Discover true identity")

ai_entity = toolkit.add_character_to_story(story, "AI 'Zero'", "antagonist")
ai_entity.add_trait("logical")
ai_entity.add_trait("emotionless")
ai_entity.add_goal("Achieve perfect order")

# Dialogue
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Captain Nova", "AI 'Zero'",
    context="conflict",
    mood="intense"
)

print("🚀 Sci-Fi Confrontation:")
for line in dialogue:
    print(f"  {line}")

# Check coherence
report = toolkit.check_story_coherence(story)
print(f"\nCoherence: {report['overall_score']:.0%}")

# Save
toolkit.export_story(story, format="json", filename="scifi_story")
```

---

## Adventure Story

Create an adventure story with a quest.

```python
from story_toolkit import StoryToolkit
from story_toolkit.core.plot import Plot

toolkit = StoryToolkit()

# Create adventure story
story = toolkit.create_story(genre="adventure", theme="discovery", complexity=4)

# Build plot manually
plot = Plot()

plot.add_plot_point("The Map", "Ancient treasure map discovered", chapter=1, importance=10)
plot.add_plot_point("The Team", "Adventurers assemble for the quest", chapter=3, importance=7)
plot.add_plot_point("The Journey", "Perilous journey through jungle", chapter=8, importance=8)
plot.add_plot_point("The Temple", "Hidden temple discovered", chapter=12, importance=9)
plot.add_plot_point("The Treasure", "Treasure found but trapped!", chapter=15, importance=10)
plot.add_plot_point("The Escape", "Narrow escape from collapsing temple", chapter=18, importance=9)

# Add subplot
plot.add_subplot(
    "The Betrayal",
    "A team member reveals their true colors",
    connected_characters=["Guide", "Leader"]
)

# Characters
leader = toolkit.add_character_to_story(story, "Indiana Jones", "protagonist")
leader.add_trait("adventurous")
leader.add_trait("resourceful")
leader.add_skill("archaeology")
leader.add_skill("survival")

guide = toolkit.add_character_to_story(story, "Local Guide", "supporting")
guide.add_trait("knowledgeable")
guide.add_trait("mysterious")

# Generate adventure dialogue
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Indiana Jones", "Local Guide",
    context="revelation",
    mood="excited"
)

print("🗺️ Adventure Dialogue:")
for line in dialogue:
    print(f"  {line}")

# Display plot timeline
print("\n📊 Plot Timeline:")
timeline = plot.get_plot_timeline()
for event in timeline:
    stars = "★" * event['importance'] + "☆" * (10 - event['importance'])
    print(f"  Ch.{event['chapter']:2d} [{stars}] {event['title']}")

# Save
toolkit.export_story(story, format="json", filename="adventure_quest")
```

---

## World Building Example

Detailed world building for a fantasy setting.

```python
from story_toolkit.core.world_builder import WorldBuilder

world = WorldBuilder()

# Create world
world.create_world("Aethoria", "fantasy")

# Add diverse locations
world.add_location("Crystal Spire", "Towering citadel of living crystal", "city")
world.add_location("Verdant Depths", "Ancient forest where trees touch clouds", "forest")
world.add_location("Ironforge Stronghold", "Mountain fortress of Dwarven clans", "city")
world.add_location("The Ashen Wastes", "Desolate wasteland from magical catastrophe", "wasteland")
world.add_location("Shadowmere", "Sunken city beneath the great lake", "underwater_city")

# Connect locations
world.connect_locations("Crystal Spire", "Verdant Depths")
world.connect_locations("Crystal Spire", "Ironforge Stronghold")
world.connect_locations("Verdant Depths", "Shadowmere")
world.connect_locations("Ironforge Stronghold", "The Ashen Wastes")

# Add complex rule system
world.add_rule("physical", "Magic is channeled through crystalline structures")
world.add_rule("physical", "The world has two moons that affect magical tides")
world.add_rule("magical", "Magic users must bond with a familiar")
world.add_rule("magical", "Forbidden magic causes soul corruption")
world.add_rule("social", "The Council of Seven governs all magical affairs")
world.add_rule("social", "Non-magic users are second-class citizens")
world.add_rule("technological", "Steam technology exists alongside magic")

# Add cultures
world.add_culture(
    "Mageborn",
    "Noble caste of magic users",
    customs=["ritual_binding", "elemental_trials", "spire_ascension"]
)

world.add_culture(
    "Dwarven Clans",
    "Underground dwellers mastering rune magic",
    customs=["forge_blessing", "ancestor_worship"]
)

# Add factions
world.add_faction(
    "Obsidian Order",
    "Secret society seeking to control all magic",
    goals=["monopolize_crystal_magic", "awaken_ancient_power"]
)

world.add_faction(
    "Freedom Alliance",
    "Rebels fighting for equality",
    goals=["equal_rights", "free_magic_access"]
)

# Display world summary
summary = world.get_world_summary()
print("🌍 World Summary:")
print(f"  Name: {summary['name']}")
print(f"  Locations: {summary['total_locations']}")
print(f"  Cultures: {summary['total_cultures']}")
print(f"  Factions: {summary['total_factions']}")
print(f"  Rules: {summary['rules_count']}")

# Validate world
issues = world.validate_world()
if issues:
    print("\n⚠️ Issues:")
    for issue in issues:
        print(f"  - {issue}")
else:
    print("\n✅ World building is complete!")
```

---

## Character Ensemble

Generate a balanced group of characters.

```python
from story_toolkit.generators.character_generator import CharacterGenerator

gen = CharacterGenerator()

# Generate a balanced 5-character ensemble
ensemble = gen.generate_ensemble(5)

print("🎭 Character Ensemble:\n")
for i, char in enumerate(ensemble, 1):
    print(f"{i}. {char.name}")
    print(f"   Role: {char.role}")
    print(f"   Age: {char.age}")
    print(f"   Traits: {', '.join(char.personality_traits)}")
    print(f"   Skills: {', '.join(char.skills)}")
    print(f"   Weaknesses: {', '.join(char.weaknesses)}")
    print(f"   Fears: {', '.join(char.fears)}")
    print()

# Generate a character with specific backstory
hero = gen.generate_with_backstory("protagonist", "redemption")
print("🎯 Hero with Backstory:")
print(f"  Name: {hero.name}")
print(f"  Background: {hero.background}")
```

---

## Dialogue Scene

Create different types of dialogue scenes.

```python
from story_toolkit.generators.dialogue_generator import DialogueGenerator

gen = DialogueGenerator()

scenes = [
    ("Elena", "Victor", "conflict", "tense", "confrontation"),
    ("Elena", "Professor Wright", "revelation", "mysterious", "confession"),
    ("Elena", "Victor", "emotional", "dramatic", "betrayal"),
    ("Kai", "Luna", "romantic", "tender", "romantic"),
]

for char1, char2, context, mood, purpose in scenes:
    print(f"\n{'='*50}")
    print(f"🎭 Scene: {purpose.upper()}")
    print(f"   Context: {context} | Mood: {mood}")
    print(f"{'='*50}")
    
    dialogue = gen.generate_dialogue(char1, char2, context=context, mood=mood)
    for line in dialogue:
        print(f"  {line}")
    
    scene = gen.create_conversation_scene(
        [{"name": char1, "role": "protagonist"},
         {"name": char2, "role": "antagonist"}],
        purpose
    )
    
    print(f"\n  📍 Setting: {scene['setting']}")
    print(f"  🌡️ Atmosphere: {scene['atmosphere']}")
```

---

## 🔥 NEW: Advanced Dialogue with AI (v2.0.0)

Generate natural, dramatic, or poetic dialogues using AI.

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Create LLM backend (Mock for testing, no API key)
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)

# Create toolkit with LLM
toolkit = StoryToolkit(llm_backend=llm)

# Advanced dialogue with different styles
styles = ["natural", "dramatic", "poetic", "humorous"]

for style in styles:
    print(f"\n{'='*50}")
    print(f"🎭 Style: {style.upper()}")
    print(f"{'='*50}")
    
    dialogue = toolkit.dialogue_gen.generate_dialogue(
        "Knight", "Dragon",
        context="final_battle",
        use_advanced=True,    # Enable AI
        style=style,
        num_lines=5
    )
    
    for line in dialogue:
        print(f"  {line}")

# Check LLM status
status = toolkit.get_llm_status()
print(f"\n🤖 LLM Status: {status}")

# Generate monologue with AI
monologue = toolkit.dialogue_gen.generate_monologue(
    "Hero", "destiny",
    mood="reflective",
    use_advanced=True
)

print("\n💭 Hero's Monologue:")
for line in monologue:
    print(f"  {line}")
```

**Output (Mock backend example):**
```
==================================================
🎭 Style: NATURAL
==================================================
  Knight: Hello Dragon.
  Dragon: Knight. I've been expecting you.
  Knight: Then you know why I'm here.
  Dragon: Yes. The time has come.
  Knight: Let's begin, then.

==================================================
🎭 Style: DRAMATIC
==================================================
  Knight: I can't believe what you've done!
  Dragon: You left me no choice, Knight.
  Knight: There's always a choice. You chose wrong.
  Dragon: We'll see who was wrong in the end.
  Knight: This isn't over.

🤖 LLM Status: {'available': True, 'provider': 'mock'}
```

---

## 🔥 NEW: LLM Integration (v2.0.0)

Complete example of integrating with different LLM backends.

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# ============================================
# 1. Mock Backend (Testing - No API Key)
# ============================================
print("1️⃣ Mock Backend (for testing)")
llm_mock = LLMFactory.create_backend(provider=LLMProvider.MOCK)
toolkit_mock = StoryToolkit(llm_backend=llm_mock)

dialogue = toolkit_mock.generate_advanced_dialogue(
    "Hero", "Villain",
    context="conflict",
    style="dramatic"
)
print(f"  Mock dialogue: {dialogue[0][:50]}...")

# ============================================
# 2. OpenAI Backend (requires API key)
# ============================================
print("\n2️⃣ OpenAI Backend (requires API key)")
# Uncomment to use
# llm_openai = LLMFactory.create_backend(
#     provider=LLMProvider.OPENAI,
#     api_key="sk-...",
#     model="gpt-3.5-turbo",
#     temperature=0.8
# )
# toolkit_openai = StoryToolkit(llm_backend=llm_openai)
# dialogue = toolkit_openai.generate_advanced_dialogue("Knight", "Dragon", "battle")

# ============================================
# 3. Local Backend (Ollama - Free)
# ============================================
print("3️⃣ Local Backend (Ollama - Free)")
print("  First install Ollama: https://ollama.ai/")
print("  Then: ollama pull llama2")
# Uncomment to use
# llm_local = LLMFactory.create_backend(
#     provider=LLMProvider.LOCAL,
#     model="llama2",
#     temperature=0.7
# )
# toolkit_local = StoryToolkit(llm_backend=llm_local)

# ============================================
# 4. Check LLM Status
# ============================================
print("\n4️⃣ LLM Status Check")
status = toolkit_mock.get_llm_status()
print(f"  Available: {status['available']}")
print(f"  Provider: {status.get('provider', 'None')}")
print(f"  Model: {status.get('model', 'None')}")

# ============================================
# 5. Generate Full Story with Advanced Dialogue
# ============================================
print("\n5️⃣ Generate Full Story with AI Dialogue")
story = toolkit_mock.generate_full_story(
    genre="fantasy",
    theme="redemption",
    num_characters=3,
    use_advanced_dialogue=True
)

print(f"  Story ID: {story['metadata'].get('id', 'N/A')}")
print(f"  Characters: {len(story['characters'])}")
print(f"  Dialogue scenes: {len(story.get('dialogue_scenes', []))}")
print(f"  Coherence: {story.get('coherence_report', {}).get('overall_score', 0):.0%}")
```

---

## Coherence Check

Analyze story coherence with detailed reporting.

```python
from story_toolkit.nlp.coherence_checker import CoherenceChecker

checker = CoherenceChecker()

# Sample story data for analysis
story_data = {
    "characters": [
        {"stage": 0, "personality": "brave and kind"},
        {"stage": 1, "personality": "brave and kind"},
        {"stage": 2, "personality": "cowardly"},  # Abrupt change!
    ],
    "events": [
        {"id": 1, "timestamp": 100, "description": "Event 1"},
        {"id": 2, "timestamp": 200, "description": "Event 2"},
        {"id": 3, "timestamp": 150, "description": "Event 3"},  # Timeline issue!
    ],
    "elements": [
        {"id": "mystery_clue", "introduced": True, "resolved": False},
        {"id": "witness_testimony", "introduced": True, "resolved": True},
        {"id": "hidden_letter", "introduced": True, "resolved": False}
    ]
}

# Generate full report
report = checker.generate_coherence_report(story_data)

print("📊 Coherence Report")
print("=" * 50)
print(f"Overall Score: {report['overall_score']:.0%}")

# Character issues
if report['character_consistency']['issues']:
    print("\n⚠️ Character Issues:")
    for issue in report['character_consistency']['issues']:
        print(f"  - {issue}")

# Timeline issues
if report['timeline']['issues']:
    print("\n⚠️ Timeline Issues:")
    for issue in report['timeline']['issues']:
        print(f"  - {issue}")

# Plot holes
if report['plot_holes']:
    print("\n⚠️ Plot Holes:")
    for hole in report['plot_holes']:
        print(f"  - {hole}")

# Recommendations
if report['recommendations']:
    print("\n💡 Recommendations:")
    for rec in report['recommendations']:
        print(f"  - {rec}")

# Quick check
is_coherent = checker.quick_check(story_data)
print(f"\nQuick Check: {'✅ Coherent' if is_coherent else '❌ Needs Work'}")
```

---

## 🎮 Run Built-in Examples

The toolkit includes ready-to-run examples:

```bash
# Simple example - quick start
python -m examples.simple_example

# Complete demo - all features
python -m examples.example

# Advanced features - deep dive (v2.0.0 includes LLM examples)
python -m examples.advanced_example
```

---

## 📊 v2.0.0 New Features Summary

| Feature | Example |
|---------|---------|
| **LLM Backends** | `LLMFactory.create_backend(provider=LLMProvider.OPENAI)` |
| **Advanced Dialogue** | `generate_dialogue(..., use_advanced=True, style="dramatic")` |
| **Dialogue Styles** | `style="natural", "dramatic", "poetic", "humorous"` |
| **LLM Status** | `toolkit.get_llm_status()` |
| **Advanced Monologue** | `generate_monologue(..., use_advanced=True)` |
| **Full Story with AI** | `generate_full_story(..., use_advanced_dialogue=True)` |

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [LLM Integration](LLM-Integration) (NEW)
- [API Reference](API-Reference)
- [Installation](Installation)
- [FAQ](FAQ)

---

*More examples available in the [examples directory](https://github.com/miladrezanezhad/story-toolkit/tree/main/examples) on GitHub.*
