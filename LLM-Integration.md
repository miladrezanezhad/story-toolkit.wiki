
## 📋 Table of Contents

- [Available Backends](#available-backends)
- [Mock Backend (Testing)](#mock-backend-testing)
- [OpenAI Setup](#openai-setup)
- [Anthropic Setup](#anthropic-setup)
- [Local LLM Setup (Ollama)](#local-llm-setup-ollama)
- [Usage Examples](#usage-examples)
- [Dialogue Styles](#dialogue-styles)
- [Troubleshooting](#troubleshooting)

---

## Available Backends

| Backend | API Key | Cost | Installation |
|---------|---------|------|--------------|
| **Mock** | ❌ No | Free | Included |
| **OpenAI** | ✅ Yes | Paid | `pip install story-toolkit[openai]` |
| **Anthropic** | ✅ Yes | Paid | `pip install story-toolkit[anthropic]` |
| **Local (Ollama)** | ❌ No | Free | `pip install story-toolkit[local]` |

---

## Mock Backend (Testing)

Perfect for testing without any API key.

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Create mock backend
llm = LLMFactory.create_backend(provider=LLMProvider.MOCK)

# Create toolkit with LLM
toolkit = StoryToolkit(llm_backend=llm)

# Check status
print(toolkit.get_llm_status())
# Output: {'available': True, 'provider': 'mock', 'model': 'mock'}

# Generate dialogue
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Knight", "Dragon",
    context="final_battle",
    use_advanced=True,
    style="dramatic",
    num_lines=5
)

for line in dialogue:
    print(line)
```

**Output:**
```
Knight: I can't believe what you've done!
Dragon: You left me no choice, Knight.
Knight: There's always a choice. You chose wrong.
Dragon: We'll see who was wrong in the end.
Knight: This isn't over.
```

---

## OpenAI Setup

### Step 1: Get API Key

1. Sign up at [OpenAI Platform](https://platform.openai.com/)
2. Go to API Keys section
3. Click "Create new secret key"
4. Copy your key (starts with `sk-...`)

### Step 2: Install

```bash
pip install story-toolkit[openai]
```

### Step 3: Use in Code

```python
import os
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Set API key
os.environ["OPENAI_API_KEY"] = "sk-your-key-here"

# Create OpenAI backend
llm = LLMFactory.create_backend(
    provider=LLMProvider.OPENAI,
    model="gpt-3.5-turbo",  # or "gpt-4"
    temperature=0.8
)

toolkit = StoryToolkit(llm_backend=llm)

# Generate advanced dialogue
dialogue = toolkit.generate_advanced_dialogue(
    "Hero", "Villain",
    context="betrayal",
    style="dramatic",
    num_lines=6
)

for line in dialogue:
    print(line)
```

---

## Anthropic Setup

### Step 1: Get API Key

1. Sign up at [Anthropic Console](https://console.anthropic.com/)
2. Go to API Keys
3. Create new key

### Step 2: Install

```bash
pip install story-toolkit[anthropic]
```

### Step 3: Use in Code

```python
import os
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Set API key
os.environ["ANTHROPIC_API_KEY"] = "sk-ant-your-key"

# Create Anthropic backend
llm = LLMFactory.create_backend(
    provider=LLMProvider.ANTHROPIC,
    model="claude-3-haiku-20240307",
    temperature=0.8
)

toolkit = StoryToolkit(llm_backend=llm)

dialogue = toolkit.generate_advanced_dialogue(
    "Hero", "Villain",
    context="final_battle",
    style="epic",
    num_lines=6
)
```

---

## Local LLM Setup (Ollama)

### Step 1: Install Ollama

```bash
# Windows / Mac / Linux
# Download from https://ollama.ai/
```

### Step 2: Pull a Model

```bash
# Recommended models (free)
ollama pull llama2      # ~3.8 GB, good quality
ollama pull mistral     # ~4.1 GB, faster
ollama pull phi         # ~1.6 GB, lightweight
```

### Step 3: Install Python Package

```bash
pip install story-toolkit[local]
```

### Step 4: Use in Code

```python
from story_toolkit import StoryToolkit
from story_toolkit.llm import LLMFactory, LLMProvider

# Create local backend (no API key needed)
llm = LLMFactory.create_backend(
    provider=LLMProvider.LOCAL,
    model="llama2",
    temperature=0.7
)

toolkit = StoryToolkit(llm_backend=llm)

dialogue = toolkit.dialogue_gen.generate_dialogue(
    "Knight", "Dragon",
    context="final_battle",
    use_advanced=True,
    style="dramatic",
    num_lines=8
)
```

---

## Usage Examples

### Example 1: All Dialogue Styles

```python
styles = ["natural", "dramatic", "poetic", "humorous"]

for style in styles:
    print(f"\n--- {style.upper()} ---")
    dialogue = toolkit.generate_advanced_dialogue(
        "Hero", "Villain",
        context="confrontation",
        style=style,
        num_lines=4
    )
    for line in dialogue:
        print(f"  {line}")
```

### Example 2: Full Story with AI Dialogue

```python
# Create full story with AI-powered dialogue
story = toolkit.generate_full_story(
    genre="fantasy",
    theme="redemption",
    num_characters=3,
    use_advanced_dialogue=True
)

print(f"Story: {story['metadata']['genre']}")
print(f"Coherence: {story['coherence_report']['overall_score']:.0%}")
```

### Example 3: Custom Temperature (Creativity Control)

```python
# Lower temperature = more consistent but less creative
llm_consistent = LLMFactory.create_backend(
    provider=LLMProvider.OPENAI,
    api_key="sk-...",
    temperature=0.3  # More predictable
)

# Higher temperature = more creative but less predictable
llm_creative = LLMFactory.create_backend(
    provider=LLMProvider.OPENAI,
    api_key="sk-...",
    temperature=0.9  # More creative
)
```

### Example 4: Check LLM Status

```python
# Check if LLM is configured
status = toolkit.get_llm_status()
print(f"Available: {status['available']}")
print(f"Provider: {status.get('provider', 'None')}")
print(f"Model: {status.get('model', 'None')}")

# Check DialogueGenerator
if toolkit.dialogue_gen.has_llm():
    info = toolkit.dialogue_gen.get_llm_info()
    print(f"Using {info['provider']} - {info['model']}")
else:
    print("No LLM configured. Using template-based dialogue.")
```

---

## Dialogue Styles

| Style | Description | Best For |
|-------|-------------|----------|
| `natural` | Everyday conversation | Realistic dialogue |
| `dramatic` | Intense, emotional | Climax scenes |
| `poetic` | Beautiful, lyrical | Romantic or magical moments |
| `humorous` | Funny, witty | Light-hearted scenes |

---

## Troubleshooting

### Issue: "No module named 'openai'"

```bash
pip install story-toolkit[openai]
```

### Issue: "Authentication Error"

Check your API key:
```python
import os
print(os.environ.get("OPENAI_API_KEY"))  # Should show your key
```

### Issue: Ollama not responding

```bash
# Check if Ollama is running
ollama list

# Start Ollama if needed
ollama serve
```

### Issue: LLM dialogue not working

```python
# Verify LLM is configured
print(toolkit.get_llm_status())

# Fall back to template if needed
dialogue = toolkit.dialogue_gen.generate_dialogue(
    "A", "B",
    use_advanced=False  # Use template-based
)
```

---

## 🔗 Related Pages

- [Getting Started](Getting-Started)
- [API Reference](API-Reference)
- [Examples](Examples)
- [FAQ](FAQ)

---

*For production use, consider caching responses to reduce API costs.*
