---
name: create-a-skill
description: Creates new Agent Skills following the Agent Skills specification. Use when the user wants to create a new skill, define a reusable agent capability, or set up a skill directory structure with SKILL.md and supporting files.
metadata:
  author: alfagen
  version: "1.0"
---

# Create a Skill

This skill helps you create new Agent Skills following the [Agent Skills specification](references/specification.md).

## When to Use This Skill

Use this skill when:
- User wants to create a new Agent Skill
- User asks to define a reusable agent capability
- User needs to set up a skill directory structure
- User mentions "skill", "agent skill", or "create skill"

## Step-by-Step Instructions

### 1. Gather Requirements

Before creating a skill, ask the user for:

- **Skill name**: A short, descriptive name (lowercase, numbers, hyphens only)
- **Description**: What the skill does and when to use it (max 1024 characters)
- **Main functionality**: The core instructions for the skill

### 2. Validate Skill Name

The skill name must:
- Be 1-64 characters
- Contain only lowercase letters (`a-z`), numbers (`0-9`), and hyphens (`-`)
- Not start or end with a hyphen
- Not contain consecutive hyphens (`--`)

**Valid examples**: `pdf-processing`, `data-analysis`, `code-review`
**Invalid examples**: `PDF-Processing`, `-pdf`, `pdf--processing`

### 3. Create Directory Structure

Create the skill directory with the following structure:

```
skill-name/
├── SKILL.md          # Required: metadata + instructions
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation
└── assets/           # Optional: templates, resources
```

### 4. Write SKILL.md

Create the `SKILL.md` file with YAML frontmatter and Markdown body:

```markdown
---
name: skill-name
description: A description of what this skill does and when to use it.
---

# Skill Title

Main instructions for the skill...

## Step-by-Step Instructions

1. Step one
2. Step two

## Examples

Example inputs and outputs...

## Edge Cases

Common edge cases and how to handle them...
```

### 5. Add Supporting Files (Optional)

- **`scripts/`**: Executable code (Python, Bash, JavaScript)
- **`references/`**: Additional documentation (REFERENCE.md, FORMS.md)
- **`assets/`**: Templates, images, data files

### 6. Validate the Skill

After creation, verify:
- [ ] Frontmatter is valid YAML
- [ ] `name` field matches directory name
- [ ] `description` is under 1024 characters
- [ ] No deeply nested reference chains
- [ ] Main `SKILL.md` is under 500 lines (recommended)

## Example Output

Here's a complete example of a minimal skill:

```
pdf-extractor/
├── SKILL.md
└── scripts/
    └── extract.py
```

**SKILL.md:**
```markdown
---
name: pdf-extractor
description: Extracts text and tables from PDF files. Use when working with PDF documents or when the user mentions PDFs, forms, or document extraction.
---

# PDF Extractor

This skill extracts text and tables from PDF files.

## Instructions

1. Read the PDF file using the provided script
2. Extract text content
3. Parse tables if present
4. Return structured output

## Usage

Run the extraction script:
\`\`\`bash
python scripts/extract.py <pdf-file>
\`\`\`
```

## Best Practices

1. **Keep it focused**: Each skill should do one thing well
2. **Be specific**: Include keywords in description to help agents identify when to use the skill
3. **Progressive disclosure**: Keep main SKILL.md concise, move details to references/
4. **Clear instructions**: Write step-by-step instructions that are easy to follow
5. **Include examples**: Show example inputs and outputs

## Common Mistakes to Avoid

- Uppercase letters in skill name
- Starting/ending skill name with hyphen
- Vague descriptions ("Helps with PDFs" vs "Extracts text from PDF files")
- Too long SKILL.md (split into references/)
- Missing required fields (`name`, `description`)

## Reference

For the complete specification, see [specification.md](references/specification.md).
