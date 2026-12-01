# shadow-protocol

An open collection of AI skills and AI agents designed to accelerate productivity.

Released under the [MIT License](./LICENSE).

### Agents

<table border="1" bordercolor="#555">
  <thead>
    <tr>
      <th>Category</th>
      <th>Name</th>
      <th>Summarized description</th>
      <th>Path</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Agent</td>
      <td>Brainstorming Partner</td>
      <td>Turns rough prompts into structured, collaborative ideation with varied ideas, constructive critique, and useful next steps.</td>
      <td><code>AI Accelerators/brainstorming-partner/agent.md</code></td>
    </tr>
    <tr>
      <td>Agent</td>
      <td>Work-companion</td>
      <td>A Microsoft 365 assistant for Outlook email, calendar, tasks, meeting preparation, and focus; requires reviewed and configured MCP tools.</td>
      <td><code>.github/agents/work-companion.agent.md</code></td>
    </tr>
  </tbody>
</table>

### Using Work-companion

Work-companion is a VS Code Copilot custom agent for Microsoft 365 only. It is
not an Outlook add-in or a standalone Microsoft 365 application. To use it:

1. Open this repository in VS Code and select **Work-companion** from the
   Copilot agent picker. Its definition is in
   [`.github/agents/work-companion.agent.md`](.github/agents/work-companion.agent.md).
2. Configure Microsoft 365 MCP servers in Copilot using **Chat: Open
   Customizations** > **MCP Servers**. Microsoft's
   [MCP catalog](https://github.com/microsoft/mcp/tree/bc2ca95869ccd360e6d992eda3ed2a7bfa3d52cc)
   lists remote Mail and Calendar servers, but its public entries do not
   publish stable tool schemas or permission scopes.
3. Before use, inspect the tenant-authorized servers' actual tools, schemas,
   publisher, tenant consent, permissions, and data retention. Make only
   reviewed Microsoft 365 tools available to the agent. Do not use wildcard
   tool access or add non-Microsoft providers.
4. Microsoft To Do, draft saving, email sending, calendar writes, persistent
   follow-up tracking, and scheduled reminders/briefs are unavailable unless
   the corresponding reviewed MCP tools are configured. Without a scheduler
   and notification service, Work-companion can only offer on-demand checks.
5. Never put passwords, tokens, or populated authentication headers in this
   repository. Work-companion asks for approval before external changes.

The agent currently has an empty tool allowlist, so it cannot access any
connected service until exact Microsoft 365 tool references are reviewed and
added to its frontmatter. This repository does not configure or authenticate
MCP servers, and runtime compatibility and account access have not been
tested.

### Skills

<table border="1" bordercolor="#555">
  <thead>
    <tr>
      <th>Category</th>
      <th>Name</th>
      <th>Summarized description</th>
      <th>Path</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Skill</td>
      <td>Agent Evaluator</td>
      <td>Assesses agent instructions and declared integrations with a weighted rubric. Read-only; does not run the agent or integrations.</td>
      <td><code>AI Evaluators/agent-evaluator/agent.md</code></td>
    </tr>
    <tr>
      <td>Skill</td>
      <td>Skill Evaluator</td>
      <td>Reviews AI skills with an evidence-based weighted rubric. Read-only; reports strengths, gaps, and an advisory recommendation.</td>
      <td><code>AI Evaluators/skill-evaluator/skill.md</code></td>
    </tr>
  </tbody>
</table>

### Templates

<table border="1" bordercolor="#555">
  <thead>
    <tr>
      <th>Category</th>
      <th>Name</th>
      <th>Summarized description</th>
      <th>Path</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Template</td>
      <td>Skill Drafter</td>
      <td>Structured template for defining a skill’s scope, workflow, evidence, safety, and output.</td>
      <td><code>Templates/skill-drafter.md</code></td>
    </tr>
    <tr>
      <td>Template</td>
      <td>Agent Drafter</td>
      <td>Structured template for documenting an agent’s instructions, tools, authorization, safety, and handoff.</td>
      <td><code>Templates/agent-drafter.md</code></td>
    </tr>
  </tbody>
</table>
