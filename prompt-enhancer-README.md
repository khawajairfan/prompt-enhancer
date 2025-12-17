# Prompt Enhancer Skill for Claude

A powerful skill that transforms your prompts into optimized, professional-grade instructions using proven prompt engineering principles.

## What This Skill Does

The Prompt Enhancer takes any prompt you write and strategically improves it by:
- Adding missing structure and context
- Including relevant examples and constraints  
- Applying domain-specific patterns (code, creative, business, etc.)
- Optimizing for LLM understanding

It uses a **two-dimensional control system**:
- **Levels (D1)**: How much enhancement — `light`, `standard`, `thorough`
- **Modifiers (D2)**: How enhancement is applied — `creative`, `structured`

---

## Package Contents

```
prompt-enhancer-skill/
├── README.md                         # This file
├── SKILL.md                          # Main skill instructions (32KB)
└── references/                       # Reference documentation
    ├── quick-reference.md            # Quick command reference
    ├── examples.md                   # Detailed usage examples  
    ├── levels.md                     # Enhancement levels guide
    └── modifiers.md                  # Style modifiers guide
```

---

## Installation in Claude

### Method 1: Upload to Claude.ai Projects (Recommended)

1. **Extract the ZIP file** to get the `prompt-enhancer-skill` folder

2. **Go to Claude.ai** and create or open a Project

3. **Click "Add Content"** (or the + button in the Project Knowledge section)

4. **Upload the files:**
   - Upload `SKILL.md` (required - this is the main skill)
   - Upload the `references/` folder files (optional but recommended for help commands)

5. **Start a new conversation** within that Project

6. **Use the skill** by typing commands like:
   ```
   perfect: write a function to parse JSON
   ```

### Method 2: Attach to Individual Conversations

1. **Extract the ZIP file**

2. **Start a new conversation** in Claude.ai

3. **Attach the `SKILL.md` file** using the attachment button (📎)

4. **Use the skill** in that conversation:
   ```
   perfect: explain machine learning
   ```

> **Note:** When attached to individual conversations, you'll need to re-attach for each new chat. Using Projects makes the skill persistent across conversations.

### Method 3: Copy-Paste the Skill

1. **Open the `SKILL.md` file** in any text editor

2. **Copy the entire contents**

3. **Paste into Claude** at the start of your conversation with a message like:
   ```
   Please use the following skill for prompt enhancement:
   
   [paste SKILL.md contents here]
   ```

4. **Use the skill** in that conversation

---

## How to Use

### Basic Usage

Simply prefix your prompt with `perfect:`:

```
perfect: write a blog post about coffee
```

Claude will return an enhanced version of your prompt.

### Enhancement Levels

Control how much enhancement is applied:

| Command | Expansion | Best For |
|---------|-----------|----------|
| `perfect light:` | 10-20% | Already decent prompts, quick polish |
| `perfect:` | 20-40% | Most cases (default) |
| `perfect thorough:` | 40-60% | Professional deliverables, complex tasks |

**Examples:**
```
perfect light: explain APIs
perfect: analyze sales data  
perfect thorough: write technical documentation
```

### Style Modifiers

Control how enhancement is applied:

| Modifier | Effect | Best For |
|----------|--------|----------|
| `creative` | Opens creative freedom, exploratory questions | Creative writing, design, ideation |
| `structured` | Adds specifications, checklists, requirements | Technical tasks, formal documents |

**Examples:**
```
perfect creative: write a story about time travel
perfect structured: implement binary search algorithm
perfect thorough structured: create API documentation
perfect light creative: brainstorm product ideas
```

### Getting Help

Use these commands to see reference documentation:

```
perfect -help        # Basic usage guide
perfect -quick       # Quick reference card
perfect -examples    # Detailed examples
perfect -levels      # Explanation of levels
perfect -modifiers   # Explanation of modifiers
```

---

## Quick Examples

### Before and After

**Original prompt:**
```
write a function to parse JSON
```

**After `perfect:`:**
```
Write a Python function to parse JSON data. Include:
- Support for JSON strings, file paths, and dictionaries as input
- Error handling for JSONDecodeError, FileNotFoundError, TypeError
- Type hints and a docstring with usage examples
- Edge case handling for empty inputs and large files
```

**After `perfect structured:`:**
```
Write a Python function to parse JSON with specifications:

FUNCTION SIGNATURE:
def parse_json(json_input: str | dict | Path) -> dict:

REQUIRED FUNCTIONALITY:
1. Accept JSON strings, Python dictionaries, or file paths
2. Return parsed dictionary or raise appropriate exception

ERROR HANDLING (must include):
- JSONDecodeError for malformed JSON
- FileNotFoundError for missing files
- TypeError for unsupported input types

VALIDATION CHECKLIST:
- [ ] All input types supported
- [ ] All error cases handled
- [ ] Type hints complete
- [ ] Docstring with examples
```

**After `perfect creative:`:**
```
Write a function to parse JSON. Consider:

What inputs might you receive—raw strings, file paths, pre-parsed data? 
How should errors surface to users—exceptions, error codes, fallback values?

Think about edge cases: What happens with empty files? Deeply nested structures?
Choose your approach for handling the unexpected.

Let the interface feel intuitive and the code tell its own story.
```

---

## Common Use Cases

| Task Type | Recommended Command |
|-----------|---------------------|
| Creative writing | `perfect creative: [prompt]` |
| Code implementation | `perfect structured: [prompt]` |
| Blog posts/articles | `perfect: [prompt]` |
| Technical documentation | `perfect thorough structured: [prompt]` |
| Design concepts | `perfect creative: [prompt]` |
| Business analysis | `perfect: [prompt]` or `perfect structured: [prompt]` |
| Brainstorming | `perfect creative: [prompt]` |
| Professional specs | `perfect thorough structured: [prompt]` |

---

## Tips for Best Results

1. **Start simple** — Use `perfect:` first, then try modifiers if needed
2. **Match task nature** — Creative tasks → `creative`, Technical tasks → `structured`
3. **Iterate** — You can enhance a prompt multiple times
4. **Trust auto-detection** — The skill automatically detects code, creative, business tasks
5. **Your specs are preserved** — Any constraints you provide are kept exactly

---

## Version Info

- **Version:** 2.0
- **Last Updated:** October 2025

---

## Troubleshooting

**Skill not working?**
- Make sure the `SKILL.md` file is properly uploaded or attached
- Check that you're using the correct command format (`perfect: [prompt]`)
- For Projects, ensure you're in the right Project conversation

**Help commands not showing details?**
- The reference files (`references/*.md`) need to be uploaded for detailed help
- Without them, basic help is still available via `perfect -help`

**Enhancement too minimal or too extensive?**
- Adjust the level: `light` for less, `thorough` for more
- The skill calibrates based on your original prompt length

---

## Support

For questions about this skill, refer to:
- The `references/examples.md` file for detailed usage examples
- The `references/levels.md` file for understanding enhancement levels
- The `references/modifiers.md` file for modifier behavior
