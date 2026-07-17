# Agent Rules

- **Workflow State Management**: Maintain state by reading and updating `workflow_status.md` and following `project_config.md` in the current workspace.
- **FOXIA Dashboard Analytics Trigger**: Whenever the user asks to design, analyze, format, or build a Power BI dashboard, or writes DAX measures, or asks about FOXIA training guidelines, the agent MUST activate the `foxia-analytics` skill. Read the instructions in [SKILL.md](file:///c:/Users/Bao%20Ngan/skills_DASH/.agents/skills/foxia-analytics/SKILL.md) to ensure correct Data Model schema mapping, DAX structure, visuals, and formatting rules.
