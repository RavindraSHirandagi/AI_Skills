# AI Skills

This repository contains a collection of skills designed to enhance the capabilities of your AI agent. These skills allow the agent to perform specialized tasks such as researching trending topics and generating social media content.

## How to Use Skills

To use a specific skill during your session with the agent, you can reference it directly using the `@` mention syntax with the path to the skill's directory.

**Syntax:**
`@[path/to/skill/directory]`

**Example:**
`@[.agent/skills/writing-linkedin-posts]`

When you mention a skill, the agent will read the instructions provided in that skill's `SKILL.md` file and follow the defined workflow.

## Available Skills

The following skills are currently available in the `.agent/skills` directory:

### 1. Writing LinkedIn Posts
*   **Path:** `@[.agent/skills/writing-linkedin-posts]`
*   **Description:** Researches top 10 trending professional topics (Stock Market, AI, Tech, etc.) for the current day, prompts you to select one, and then generates 5 professional, concise LinkedIn posts with hashtags.
*   **Use Case:** When you need to post a professional update or share industry news on LinkedIn.

### 2. Writing Facebook Posts
*   **Path:** `@[.agent/skills/writing-facebook-posts]`
*   **Description:** Researches top 10 general trending topics, prompts you for a selection, and generates 5 short, engaging Facebook video/text post ideas with hashtags.
*   **Use Case:** When you want to engage with your friends or followers on Facebook with trending content.

## Creating New Skills

You can create new skills by adding a new directory in `.agent/skills/` containing a `SKILL.md` file. Refer to `antigravity-skill-creator.md` for more details on how to structure your skills.
