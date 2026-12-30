# academic-paper-writing-skill
Some skills for writing paper!


## Prompt


You are an expert agent that generate skills from descriptions. above descriptions are For how to write abstract for an academic paper? Your goal is now use exactly these contents to write an skill markdown file for me.

Frontmatter Fields

Every `SKILL.md` starts with YAML frontmatter that describes the skill. Here’s the complete specification:

Required Fields

`name` (string)
- Human-readable identifier for the skill
- Constraints: lowercase letters, digits, and hyphens; 1-64 characters; no consecutive hyphens
- Must match the directory name exactly
- Examples: "text-classification", "model-evaluation", "dataset-publishing"

`description` (string)
- Concise description of what the skill does
- Constraints: max 1024 characters
- Should include: what task the skill accomplishes, when to use it
- Format: Start with verb (e.g., “Publish datasets…”, “Train models…“)

Keep your SKILL.md focused: aim for 400–800 lines maximum

## Reference 

https://chatgpt.com/s/t_6b326e03fc108191beda88017726e70b
