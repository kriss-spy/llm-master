# llm-master

## Run
```bash
uv run python -m llm_master
```

## Project structure
- `src/llm_master/` - source package (not `llm_master/` at root)
- `src/llm_master/__main__.py` - app entrypoint, defines `LLMMaster(App)`
- `src/llm_master/__init__.py` - exports `main`

## Tech stack
- [Textual](https://textual.textualize.io/) TUI framework

## Commands
```bash
uv sync          # install dependencies
```

## Notes
- No tests exist yet
- No lint/typecheck/configured tooling beyond what's in pyproject.toml

<skills_system priority="1">

## Available Skills

<!-- SKILLS_TABLE_START -->
<usage>
When users ask you to perform tasks, check if any of the available skills below can help complete the task more effectively. Skills provide specialized capabilities and domain knowledge.

How to use skills:
- Invoke: Bash("openskills read <skill-name>")
- The skill content will load with detailed instructions on how to complete the task
- Base directory provided in output for resolving bundled resources (references/, scripts/, assets/)

Usage notes:
- Only use skills listed in <available_skills> below
- Do not invoke a skill that is already loaded in your context
- Each skill invocation is stateless
</usage>

<available_skills>

<skill>
<name>docfirst</name>
<description>Documentation-first development workflow for OpenCode. Create structured task documentation before coding, track progress, and maintain state across sessions. Works standalone or integrates with OpenSpec. Use when starting a new task, continuing work after interruption, or when user mentions documentation-first practices.</description>
<location>global</location>
</skill>

<skill>
<name>frontend-design</name>
<description>Create distinctive, production-grade frontend interfaces with high design quality. Use this skill when the user asks to build web components, pages, artifacts, posters, or applications (examples include websites, landing pages, dashboards, React components, HTML/CSS layouts, or when styling/beautifying any web UI). Generates creative, polished code and UI design that avoids generic AI aesthetics.</description>
<location>global</location>
</skill>

<skill>
<name>tui-development</name>
<description>Build terminal user interface (TUI) applications. Use when users want to create TUIs, command-line interfaces with rich UI, dashboard apps in the terminal, or mention OpenTUI, Textualize/textual, or building apps that run in the terminal. Also use when users mention building CLI tools with interactive UI, terminal dashboards, or TUI frameworks.</description>
<location>global</location>
</skill>

<skill>
<name>ui-skills</name>
<description>"Opinionated, evolving constraints to guide agents when building interfaces"</description>
<location>global</location>
</skill>

<skill>
<name>ui-ux-designer</name>
<description>Create interface designs, wireframes, and design systems. Masters user research, accessibility standards, and modern design tools.</description>
<location>global</location>
</skill>

</available_skills>
<!-- SKILLS_TABLE_END -->

</skills_system>
