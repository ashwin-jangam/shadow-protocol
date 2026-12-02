# shadow-protocol

An open collection of AI skills and AI agents designed to accelerate productivity.

Released under the [MIT License](./LICENSE).

### Platform availability

- **PBI Developer Associate:** Available as a VS Code GitHub Copilot custom
  agent at `.github/agents/pbi-developer-associate.agent.md` and a Claude Code
  subagent at `.claude/agents/pbi-developer-associate.md`. Both use the shared
  instructions in `AI Accelerators/pbi-developer-associate/agent.md`. They
  provide read/search tools only; no live Power BI integration is included.
- **Brainstorming Partner:** The instructions in
  `AI Accelerators/brainstorming-partner/agent.md` are a conversation-only
  prompt. No host-specific agent entry is included; load the instructions
  manually in an assistant that supports custom instructions. Host setup and
  compatibility are not verified here.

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
      <td>Turns rough prompts into distinct ideas, constructive critique, comparisons, and useful next steps.</td>
      <td><code>AI Accelerators/brainstorming-partner/agent.md</code></td>
    </tr>
    <tr>
      <td>Agent</td>
      <td>PBI Developer Associate</td>
      <td>Turns business requests into build-ready Power BI feature specs.</td>
      <td><code>AI Accelerators/pbi-developer-associate/agent.md</code></td>
    </tr>
  </tbody>
</table>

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
