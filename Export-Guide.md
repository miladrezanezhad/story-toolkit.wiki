
# 📄 Export Guide (v2.2.0)

Complete guide for exporting your stories to PDF, EPUB, HTML, and Bionic Reading format.

---

## 📋 Table of Contents

- [Available Formats](#available-formats)
- [Installation](#installation)
- [PDF Export](#pdf-export)
- [EPUB Export](#epub-export)
- [HTML Export](#html-export)
- [Bionic Reading](#bionic-reading)
- [Complete Examples](#complete-examples)
- [Troubleshooting](#troubleshooting)

---

## Available Formats

| Format | Use Case | Styles/Templates |
|--------|----------|------------------|
| **PDF** | Print books, publishers, screen | PRINT, MANUSCRIPT, EBOOK |
| **EPUB** | eBooks (Amazon, Kobo, Apple) | Standard |
| **HTML** | Web pages | MODERN, CLASSIC, DARK, MINIMAL |
| **Bionic** | Faster reading | Strength 1-3 |

---

## Installation

```bash
# Install all export dependencies
pip install story-toolkit[export]

# Or install individually
pip install reportlab   # PDF export
pip install ebooklib    # EPUB export
```

---

## PDF Export

### Basic PDF Export

```python
from story_toolkit import StoryToolkit
from story_toolkit.exporters import PDFExporter, ExportConfig, PDFStyle

# Create a story
toolkit = StoryToolkit()
story = toolkit.create_story("fantasy", "courage")

# Add content to chapters
for stage in story['plot']['main_plot']:
    stage['content'] = "Once upon a time, in a land far away..."

# Export to PDF
config = ExportConfig(
    title="The Crystal Saga",
    author="Kai the Brave",
    pdf_style=PDFStyle.PRINT
)
exporter = PDFExporter(config)
exporter.export(story, "my_story.pdf")
```

### PDF Styles

| Style | Use Case | Font | Spacing |
|-------|----------|------|---------|
| `PRINT` | Standard books | Times | Normal |
| `MANUSCRIPT` | Publishers | Courier | Double |
| `EBOOK` | Screen reading | Helvetica | Wide |

### Export with Different Styles

```python
# Print style (for books)
config = ExportConfig(title="My Book", author="Me", pdf_style=PDFStyle.PRINT)
exporter = PDFExporter(config)
exporter.export(story, "book_print.pdf")

# Manuscript style (for publishers)
config.pdf_style = PDFStyle.MANUSCRIPT
exporter.export(story, "book_manuscript.pdf")

# eBook style (for screen)
config.pdf_style = PDFStyle.EBOOK
exporter.export(story, "book_ebook.pdf")
```

### Convenience Methods

```python
# Export directly with specific style
exporter.export_manuscript(story, "manuscript.pdf")
exporter.export_ebook(story, "ebook.pdf")
```

---

## EPUB Export

EPUB is the standard format for eBooks (compatible with Amazon Kindle, Apple Books, Kobo).

```python
from story_toolkit import StoryToolkit
from story_toolkit.exporters import EPUBExporter, ExportConfig

# Create story
toolkit = StoryToolkit()
story = toolkit.create_story("fantasy", "courage")

# Add content
for stage in story['plot']['main_plot']:
    stage['content'] = "Your story content here..."

# Export to EPUB
config = ExportConfig(
    title="The Crystal Saga",
    author="Kai the Brave",
    language="en"
)
exporter = EPUBExporter(config)
exporter.export(story, "my_story.epub")
```

### Reading EPUB Files

| Platform | App |
|----------|-----|
| Windows | Calibre, Sumatra PDF |
| Mac | Apple Books |
| Android | Google Play Books |
| iPhone/iPad | Apple Books |

---

## HTML Export

### Basic HTML Export

```python
from story_toolkit import StoryToolkit
from story_toolkit.exporters import HTMLExporter, ExportConfig, HTMLTemplate

# Create story
toolkit = StoryToolkit()
story = toolkit.create_story("fantasy", "courage")

# Export to HTML
config = ExportConfig(
    title="The Crystal Saga",
    author="Kai the Brave",
    html_template=HTMLTemplate.MODERN
)
exporter = HTMLExporter(config)
exporter.export(story, "my_story.html")
```

### HTML Templates

| Template | Description | Best For |
|----------|-------------|----------|
| `MODERN` | Responsive, colorful | General reading |
| `CLASSIC` | Book-style with dropcaps | Traditional feel |
| `DARK` | Dark background | Night reading |
| `MINIMAL` | Clean, lightweight | Fast loading |

### Export All Templates

```python
templates = [
    (HTMLTemplate.MODERN, "story_modern.html"),
    (HTMLTemplate.CLASSIC, "story_classic.html"),
    (HTMLTemplate.DARK, "story_dark.html"),
    (HTMLTemplate.MINIMAL, "story_minimal.html")
]

for template, filename in templates:
    config = ExportConfig(
        title="My Story",
        author="Me",
        html_template=template
    )
    exporter = HTMLExporter(config)
    exporter.export(story, filename)
    print(f"✅ Created: {filename}")
```

---

## Bionic Reading

Bionic Reading makes text easier to read by bolding the first letters of words.

### Basic Usage

```python
from story_toolkit.exporters import to_bionic

text = "This is a normal sentence that can be read faster."

# Strength 1: bold first letter
bionic1 = to_bionic(text, strength=1)
print(bionic1)

# Strength 2: bold first two letters
bionic2 = to_bionic(text, strength=2)
print(bionic2)
```

**Output:**
```
**T**his **i**s **a** **n**ormal **s**entence **t**hat **c**an **b**e **r**ead **f**aster.
**Th**is **is** **a** **no**rmal **se**ntence **th**at **ca**n **be** **re**ad **fa**ster.
```

### HTML Output

```python
# Get HTML with <strong> tags
bionic_html = to_bionic(text, strength=1, as_html=True)
print(bionic_html)
```

**Output:**
```html
<strong>T</strong>his <strong>i</strong>s <strong>a</strong> <strong>n</strong>ormal...
```

### Process Entire Story

```python
from story_toolkit.exporters import process_story

# Apply Bionic Reading to whole story
bionic_story = process_story(story, strength=2)

# The story now has Bionic formatting in dialogue and descriptions
```

---

## Complete Examples

### Example 1: Export to All Formats

```python
from story_toolkit import StoryToolkit
from story_toolkit.exporters import PDFExporter, EPUBExporter, HTMLExporter
from story_toolkit.exporters import ExportConfig, PDFStyle, HTMLTemplate

# Create story
toolkit = StoryToolkit()
story = toolkit.create_story("fantasy", "courage")

# Add content to each chapter
content = """
Once upon a time, in the kingdom of Eldoria, a young hero named Kai
discovered an ancient map hidden in his grandfather's attic.
The map led to the legendary Sun Sword, the only weapon that could
defeat the Dark Lord who threatened the realm.
"""

for stage in story['plot']['main_plot']:
    stage['content'] = content * 3  # Repeat for length

# PDF Export
config = ExportConfig(title="The Crystal Saga", author="Kai")
config.pdf_style = PDFStyle.PRINT
pdf_exporter = PDFExporter(config)
pdf_exporter.export(story, "crystal_saga.pdf")
print("✅ PDF created")

# EPUB Export
epub_exporter = EPUBExporter(config)
epub_exporter.export(story, "crystal_saga.epub")
print("✅ EPUB created")

# HTML Export (Modern)
config.html_template = HTMLTemplate.MODERN
html_exporter = HTMLExporter(config)
html_exporter.export(story, "crystal_saga.html")
print("✅ HTML created")

# Bionic Reading version
from story_toolkit.exporters import process_story
bionic_story = process_story(story, strength=2)

print("\n✅ All exports completed!")
```

### Example 2: Export with Cover Image

```python
config = ExportConfig(
    title="The Crystal Saga",
    author="Kai the Brave",
    cover_image="cover.jpg"  # Path to your cover image
)

exporter = EPUBExporter(config)
exporter.export(story, "story_with_cover.epub")
```

### Example 3: Batch Export Multiple Stories

```python
from story_toolkit import StoryToolkit
from story_toolkit.exporters import PDFExporter, ExportConfig, PDFStyle
import os

stories = [
    {"name": "Fantasy_Adventure", "genre": "fantasy", "theme": "courage"},
    {"name": "Mystery_Thriller", "genre": "mystery", "theme": "truth"},
    {"name": "SciFi_Saga", "genre": "sci_fi", "theme": "survival"}
]

toolkit = StoryToolkit()

for s in stories:
    print(f"\n📖 Processing: {s['name']}")
    
    # Create story
    story = toolkit.create_story(s['genre'], s['theme'])
    
    # Add placeholder content
    for stage in story['plot']['main_plot']:
        stage['content'] = f"This is the {s['name']} story. " * 50
    
    # Export to PDF
    config = ExportConfig(title=s['name'], author="Story Toolkit")
    exporter = PDFExporter(config)
    filename = f"{s['name']}.pdf"
    exporter.export(story, filename)
    print(f"  ✅ Created: {filename} ({os.path.getsize(filename)} bytes)")

print("\n🎉 Batch export completed!")
```

---

## Troubleshooting

### Issue: "reportlab not installed"

```bash
pip install reportlab
```

### Issue: "ebooklib not installed"

```bash
pip install ebooklib
```

### Issue: PDF has no content

Make sure to add content to story stages:

```python
for stage in story['plot']['main_plot']:
    stage['content'] = "Your story text here..."
```

### Issue: EPUB not opening in reader

Some readers require specific formatting. Try:

```python
config = ExportConfig(
    title="My Story",
    author="Me",
    language="en"
)
# EPUB is standard format, should work in all readers
```

### Issue: HTML looks wrong in dark mode

Use the `DARK` template for night reading:

```python
config.html_template = HTMLTemplate.DARK
```

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [Memory Guide](Memory-Guide)
- [Templates Guide](Templates-Guide)
- [API Reference](API-Reference)

---

*Export your stories and share them with the world! 📚*
