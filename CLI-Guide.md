
# 💻 CLI Guide (v2.2.2)

Complete guide for using Story Toolkit from the command line.

---

## 📋 Table of Contents

- [What is CLI?](#what-is-cli)
- [Installation](#installation)
- [Basic Commands](#basic-commands)
- [Story Commands](#story-commands)
- [Template Commands](#template-commands)
- [Complete Examples](#complete-examples)
- [Troubleshooting](#troubleshooting)

---

## What is CLI?

CLI (Command Line Interface) allows you to use Story Toolkit without writing Python code.

**Benefits:**
- ⚡ Quick story generation
- 🔧 No Python coding required
- 📦 Easy integration with scripts
- 🚀 Perfect for automation

---

## Installation

```bash
# Install Story Toolkit (CLI included)
pip install story-toolkit

# Verify installation
story-toolkit --help
```

**Output:**
```
usage: story-toolkit [-h] {story,template} ...

Story Development Toolkit - Command Line Interface

positional arguments:
  {story,template}  Available commands
    story           Story management
    template        Template management

options:
  -h, --help        show this help message and exit
```

---

## Basic Commands

### Get Help

```bash
# Main help
story-toolkit --help

# Story help
story-toolkit story --help

# Template help
story-toolkit template --help
```

---

## Story Commands

### Create a New Story

```bash
# Basic story
story-toolkit story new --genre fantasy --theme courage

# With complexity level
story-toolkit story new --genre sci_fi --theme survival --complexity 5

# Save to JSON file
story-toolkit story new --genre fantasy --theme courage --output my_story.json
```

### Story Parameters

| Parameter | Short | Choices | Default | Description |
|-----------|-------|---------|---------|-------------|
| `--genre` | `-g` | fantasy, mystery, romance, adventure, sci_fi | Required | Story genre |
| `--theme` | `-t` | any text | Required | Story theme |
| `--complexity` | `-c` | 1-5 | 3 | Story complexity |
| `--output` | `-o` | filename | None | Save to JSON file |

### List Stories

```bash
# List all stories in database
story-toolkit story list
```

**Output:**
```
📚 Found 2 stories:
   📖 My Epic Story (ID: a1b2c3d4)
      Genre: fantasy | Theme: courage
      Created: 2026-05-08 14:30
   📖 Mystery Case (ID: e5f6g7h8)
      Genre: mystery | Theme: justice
      Created: 2026-05-08 15:45
```

---

## Template Commands

### List Templates

```bash
# List all available templates
story-toolkit template list
```

**Output:**
```
📚 Available templates (5):

   📋 hero_journey
      Genre: fantasy, adventure
      Stages: 12
      Description: The classic hero's journey structure (Campbell's monomyth)...

   📋 three_act
      Genre: general
      Stages: 3
      Description: Standard three-act structure (Setup, Confrontation, Resolution)...

   📋 mystery_clues
      Genre: mystery
      Stages: 5
      Description: Classic mystery story structure with clues and suspects...

   📋 romance_beat
      Genre: romance
      Stages: 15
      Description: 15-beat romance structure based on 'Romancing the Beat'...

   📋 horror_cycle
      Genre: horror
      Stages: 6
      Description: Classic horror structure with rising terror...
```

### Use a Template

```bash
# Basic template usage
story-toolkit template use hero_journey

# With custom theme
story-toolkit template use three_act --theme redemption

# Save to file
story-toolkit template use hero_journey --output epic_story.json
```

### Template Parameters

| Parameter | Short | Choices | Default | Description |
|-----------|-------|---------|---------|-------------|
| `template` | - | hero_journey, three_act, mystery_clues, romance_beat, horror_cycle | Required | Template name |
| `--theme` | `-t` | any text | adventure | Story theme |
| `--output` | `-o` | filename | None | Save to JSON file |

---

## Complete Examples

### Example 1: Create and Save Story

```bash
# Step 1: Create story and save to file
story-toolkit story new --genre fantasy --theme courage --output my_story.json

# Step 2: View the file
cat my_story.json | head -20

# Step 3: Use the story in Python (optional)
python -c "
import json
with open('my_story.json') as f:
    story = json.load(f)
    print(f'Story: {story[\"metadata\"][\"genre\"]}/{story[\"metadata\"][\"theme\"]}')
"
```

### Example 2: Create Epic Fantasy with Template

```bash
# Create story using Hero's Journey template
story-toolkit template use hero_journey --theme redemption --output epic.json

# Check how many stages
python -c "
import json
with open('epic.json') as f:
    story = json.load(f)
    stages = story['plot']['main_plot']
    print(f'Created {len(stages)} stages:')
    for i, s in enumerate(stages[:3], 1):
        print(f'  {i}. {s[\"stage\"]}')
    print('  ...')
"
```

### Example 3: Multiple Stories Script

Create a file `generate_stories.sh` (Linux/Mac) or `generate_stories.bat` (Windows):

**Linux/Mac (generate_stories.sh):**
```bash
#!/bin/bash

# Generate multiple stories
story-toolkit story new --genre fantasy --theme courage --output fantasy.json
story-toolkit story new --genre mystery --theme justice --output mystery.json
story-toolkit story new --genre sci_fi --theme survival --output scifi.json

# Generate template stories
story-toolkit template use hero_journey --theme adventure --output hero.json
story-toolkit template use mystery_clues --theme whodunnit --output detective.json

echo "✅ Generated 5 stories!"
ls -la *.json
```

**Windows (generate_stories.bat):**
```batch
@echo off
REM Generate multiple stories
story-toolkit story new --genre fantasy --theme courage --output fantasy.json
story-toolkit story new --genre mystery --theme justice --output mystery.json
story-toolkit story new --genre sci_fi --theme survival --output scifi.json

story-toolkit template use hero_journey --theme adventure --output hero.json
story-toolkit template use mystery_clues --theme whodunnit --output detective.json

echo ✅ Generated 5 stories!
dir *.json
```

### Example 4: Pipeline with jq (JSON processor)

```bash
# Create story and extract metadata
story-toolkit story new --genre fantasy --theme courage --output story.json

# Extract genre using jq
cat story.json | jq '.metadata.genre'

# Extract theme
cat story.json | jq '.metadata.theme'

# Count chapters
cat story.json | jq '.plot.main_plot | length'
```

### Example 5: Batch Generation Loop

```bash
# Generate stories for all genres
for genre in fantasy mystery romance adventure sci_fi; do
    story-toolkit story new --genre $genre --theme test --output "${genre}_story.json"
    echo "Created: ${genre}_story.json"
done
```

**Output:**
```
Created: fantasy_story.json
Created: mystery_story.json
Created: romance_story.json
Created: adventure_story.json
Created: sci_fi_story.json
```

### Example 6: Create and Export Workflow

```bash
# 1. Create story with template
story-toolkit template use hero_journey --theme courage --output story.json

# 2. Use Python to add content and export
python -c "
from story_toolkit import StoryToolkit
from story_toolkit.exporters import PDFExporter, ExportConfig, PDFStyle
import json

# Load story
with open('story.json') as f:
    story = json.load(f)

# Add content to stages
for stage in story['plot']['main_plot']:
    stage['content'] = f'Chapter {stage[\"stage\"]}: The hero continues their journey...'

# Export to PDF
config = ExportConfig(title='My Story', author='Me', pdf_style=PDFStyle.PRINT)
exporter = PDFExporter(config)
exporter.export(story, 'my_story.pdf')

print('✅ PDF created: my_story.pdf')
"
```

---

## Troubleshooting

### Issue: Command not found

```bash
# Try with python -m
python -m story_toolkit.cli.main --help

# Or reinstall
pip install --upgrade story-toolkit
```

### Issue: Module not found

```bash
# Make sure story-toolkit is installed
pip list | grep story-toolkit

# Reinstall if needed
pip uninstall story-toolkit -y
pip install story-toolkit
```

### Issue: Invalid genre

```bash
# Valid genres:
story-toolkit story new --genre fantasy --theme test
story-toolkit story new --genre mystery --theme test
story-toolkit story new --genre romance --theme test
story-toolkit story new --genre adventure --theme test
story-toolkit story new --genre sci_fi --theme test
```

### Issue: Invalid template name

```bash
# List valid templates
story-toolkit template list

# Valid template names:
# hero_journey, three_act, mystery_clues, romance_beat, horror_cycle
```

### Issue: Output file not created

```bash
# Check write permissions
ls -la .

# Use absolute path
story-toolkit story new --genre fantasy --theme test --output /tmp/my_story.json
```

---

## Quick Reference Card

```bash
# Story Management
story-toolkit story new --genre <genre> --theme <theme>
story-toolkit story new --genre fantasy --theme courage --output story.json
story-toolkit story list

# Template Management
story-toolkit template list
story-toolkit template use <template>
story-toolkit template use hero_journey --output epic.json
story-toolkit template use three_act --theme redemption
```

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [Templates Guide](Templates-Guide)
- [Export Guide](Export-Guide)
- [API Reference](API-Reference)

---

*Write stories from the command line! 💻*

