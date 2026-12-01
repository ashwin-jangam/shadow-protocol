# Using agents and skills with VS Code Copilot and Claude Code

This guide covers the two supported developer workflows in this repository:
VS Code with GitHub Copilot and Claude Code. Their discovery formats differ,
so a Markdown instruction file is not automatically a usable agent or skill
on every platform.

## What is currently registered

- **PBI Developer Associate** has native entry files for both platforms:
  [Copilot agent](../.github/agents/pbi-developer-associate.agent.md) and
  [Claude Code subagent](../.claude/agents/pbi-developer-associate.md). Both
  refer to the shared
  [instructions](./pbi-developer-associate/agent.md).
- **Brainstorming Partner** has shared instructions at
  [agent.md](./brainstorming-partner/agent.md), but no native entry file. It
  will not appear automatically in either platform's agent list.
- **Agent Evaluator** and **Skill Evaluator** are instruction files at
  [agent-evaluator/agent.md](../AI%20Evaluators/agent-evaluator/agent.md) and
  [skill-evaluator/skill.md](../AI%20Evaluators/skill-evaluator/skill.md).
  They are not currently installed as native skills or agents.

To use an unregistered instruction file, open or attach it as context and ask
the assistant to follow it for the current task. This is manual use, not
automatic discovery.

## VS Code with GitHub Copilot

### Use a registered agent

1. Open this repository as the VS Code workspace.
2. Open Copilot Chat and switch to **Agent** mode.
3. Choose **PBI Developer Associate** from the agent picker.
4. Describe the request and provide any authorized context it needs.

The agent entry is in `.github/agents/`. Its available tools are limited to
reading and searching. It does not have Power BI Desktop or Service access.

### Use another instruction file for one task

Open or attach the relevant `agent.md` or `skill.md` in chat, then ask Copilot
to follow it for that task. For example:

> Follow `AI Accelerators/brainstorming-partner/agent.md` to help me explore
> this idea.

### Add a native skill

Copilot discovers workspace skills in `.github/skills/<skill-name>/SKILL.md`.
The folder name and the skill's `name` must match. The existing evaluator
instruction files are not in this format, so they must be adapted before they
can be discovered as skills.

Once installed, a skill can load when relevant; user-invocable skills can also
be selected from the `/` menu. See the [VS Code Agent Skills
guide](https://code.visualstudio.com/docs/agent-customization/agent-skills)
for current setup and invocation details.

## Claude Code

### Use a registered agent

1. Open this repository root in Claude Code.
2. Ask Claude Code to use the `pbi-developer-associate` subagent for your
   request.
3. Provide the business request and any authorized context.

Claude Code discovers project subagents in `.claude/agents/`. The current PBI
subagent uses read-only tools and shares the instructions in
`AI Accelerators/pbi-developer-associate/agent.md`.

### Use another instruction file for one task

Ask Claude Code to read and follow the file for the current task. For example:

> Read `AI Accelerators/brainstorming-partner/agent.md` and follow its
> instructions to help me explore this idea.

This does not register the file as a reusable subagent.

### Add a native skill

Claude Code discovers project skills in
`.claude/skills/<skill-name>/SKILL.md`. After a skill is installed, invoke it
with `/skill-name` or let Claude use it when relevant. The existing evaluator
instruction files are not in this format and will not be discovered as skills
until adapted.

See Claude Code's documentation for
[subagents](https://code.claude.com/docs/en/sub-agents) and
[skills](https://code.claude.com/docs/en/skills).

## Keep shared instructions portable

- Keep reusable behavior in the shared instruction file; keep host-specific
  metadata and tool limits in each platform entry.
- Make each entry point to the shared file instead of copying its full
  instructions.
- Check that tool names, permissions, paths, and frontmatter match the target
  platform.
- Review the files before use. Instructions do not provide integrations or
  grant permissions.
- Test agent and skill discovery separately in each platform. Do not claim a
  feature or integration works until it has been verified there.
