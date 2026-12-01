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
      <td>PBI Developer Associate</td>
      <td>Guides Power BI developers from business requests through KPI contracts, semantic models, DAX, M, validation, visuals, RLS, and deployment planning.</td>
      <td><code>.github/agents/pbi-developer-associate.agent.md</code></td>
    </tr>
  </tbody>
</table>

### Using PBI Developer Associate

PBI Developer Associate is a VS Code Copilot custom agent, not a Power BI
Desktop extension or Power BI deployment connector. Its workspace definition
is [`.github/agents/pbi-developer-associate.agent.md`](.github/agents/pbi-developer-associate.agent.md),
and the detailed specification is in
[`AI Accelerators/pbi-developer-associate/agent.md`](./AI%20Accelerators/pbi-developer-associate/agent.md).

The agent uses one **Analytics Design Pack** to maintain traceability across
decision questions, KPI contracts, model and DAX proposals, Power Query/M,
validation findings, visual specifications, RLS test cases, UAT, and deployment
planning.

The repository definition does not claim any Power BI, file-write, model,
security, or deployment tools. Configure and authorize such tools separately
before requesting live execution or writes. Until an integration is present,
the agent must report the operation as unavailable or provide a review-only
proposal. It will not claim that M or DAX was execution-tested, RLS was
deployed, or a release succeeded without confirmed host output.

The default behavior is review-first:

- KPI contracts require developer approval before downstream artifacts are
  treated as approved.
- Contract changes re-trigger impacted validation and traceability updates.
- Static validation does not certify numeric correctness.
- Live numeric validation requires trusted expected values or an authoritative
  result and an authorized model/environment.
- RLS and deployment require exact previews and developer approval.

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
