<div align="center">

## Hi there, I’m Manuele-T.

Specialist Customer Care professional at Barclays with a First-Class Honours degree in Computing, building agentic AI systems in parallel, with security built in: least privilege, human approval and traceability.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/manueletacchetti)

</div>

---

### Latest Release: Claude Model Router — Does Delegating to Cheaper Models Save Money?

<table>
  <tr>
    <th width="45%" align="left">Opus vs Haiku Subagents, Measured over Nearly 800 Runs</th>
    <th width="55%" align="left">Tech Stack</th>
  </tr>
  <tr>
    <td width="45%"><img src="screenshots/claude-model-router.png" width="100%" /></td>
    <td width="55%"><b>Core:</b> Claude Code (skills, subagents, headless runs), Python (stdlib-only transcript checker)<br><b>Method:</b> Real open-source codebases, hidden tests, blind scoring, rules fixed before each run, cost split per model<br><b>Results:</b> On big reviews, Opus with Haiku helpers found more real errors than Opus alone for less than half the cost. On coding, Haiku plus one Opus review cost 61% less than Opus alone<br>A skill that picks the cheapest setup that still does the job, and a checker that reads Claude Code's own transcripts to prove which model actually ran. Five rounds of tests, several shaped by Reddit feedback.<br><br><img src="https://img.shields.io/github/stars/Manuele-T/claude-model-router?style=social" /><br><br><a href="https://github.com/Manuele-T/claude-model-router"><b>View Repository →</b></a></td>
  </tr>
</table>

---

### Featured: Agent Troops — Secure Agent Teams for Claude Code

<table>
  <tr>
    <th width="45%" align="left">Least Privilege &amp; Human Approval for Agentic AI</th>
    <th width="55%" align="left">Tech Stack</th>
  </tr>
  <tr>
    <td width="45%"><img src="screenshots/agent-troops.png" width="100%" /></td>
    <td width="55%"><b>Core:</b> Python, Claude Code (hooks, subagents, plugin)<br><b>Security:</b> Least privilege, data loss prevention, policy-as-code<br><b>Interface:</b> Live approval dashboard, CI-ready audit<br>Builds a task-specific agent team where each agent gets only the permissions its job needs, and every outward call waits for a human Allow or Deny.<br><br><a href="https://github.com/Manuele-T/agent-troops"><b>View Repository →</b></a></td>
  </tr>
</table>

---

### Featured: Hermes Autonomous Builder — Agentic Web-App Pipeline

<table>
  <tr>
    <th width="45%" align="left">Discord-Controlled Autonomous Deployment</th>
    <th width="55%" align="left">Tech Stack</th>
  </tr>
  <tr>
    <td width="45%"><img src="screenshots/autonomous-builder.png" width="100%" /></td>
    <td width="55%"><b>Core:</b> Hermes Agent, DeepSeek V4 (OpenRouter)<br><b>Interface:</b> Discord gateway<br><b>Deploy:</b> Vercel, GitHub CLI, Neon<br>Turns a plain-language request into a deployed web app, with human approval gates and a code-review subagent that halts deployment on any security violation.<br><br><a href="https://github.com/Manuele-T/Autonomous-Builder"><b>View Repository →</b></a></td>
  </tr>
</table>

---

### Featured: Slack Summariser — Local RAG

<table>
  <tr>
    <th width="45%" align="left">On-Device Retrieval-Augmented Generation</th>
    <th width="55%" align="left">Tech Stack</th>
  </tr>
  <tr>
    <td width="45%"><img src="screenshots/slack-summariser.png" width="100%" /></td>
    <td width="55%"><b>Core:</b> Python, Haystack, Ollama (local LLM)<br><b>Retrieval:</b> Persistent <b>ChromaDB</b> vector store<br><b>Pattern:</b> Retrieval-Augmented Generation (RAG)<br>Summarises the Slack day into five bullets and answers semantic queries across the full history, entirely on-device with no cloud or API keys.<br><br><a href="https://github.com/Manuele-T/slack-summariser-local-rag"><b>View Repository →</b></a></td>
  </tr>
</table>

---

### Featured: CodeWise — Prompt-Injection-Hardened AI Code Reviewer

<table>
  <tr>
    <th width="45%" align="left">Defense-in-Depth LLM Security</th>
    <th width="55%" align="left">Tech Stack</th>
  </tr>
  <tr>
    <td width="45%"><img src="screenshots/codewise.png" width="100%" /></td>
    <td width="55%"><b>Core:</b> React, Vite, Tailwind CSS<br><b>Backend:</b> Vercel Serverless Functions, OpenAI (gpt-4o-mini)<br><b>Security:</b> Input sanitisation, system-prompt hardening, output validation<br>Returns structured senior-engineer code reviews as strict JSON, blocking jailbreak attempts and intercepting injected output before it reaches the client.<br><br><a href="https://github.com/Manuele-T/codewise-ai-reviewer"><b>View Repository →</b></a></td>
  </tr>
</table>

---

### Active Projects

| **Agent Tooling** | **Agents & Automation** |
| :--- | :--- |
| **[Hermes Agent Control Surface](https://github.com/Manuele-T/hermes-agent-control-surface)**<br>Live PixiJS "room" of Hermes agents you can watch and act on — reassign, cancel, approve dangerous commands remotely.<br><br>![Stack](https://img.shields.io/badge/FastAPI-React-black) | **[AI Marketing Assistant](https://github.com/Manuele-T/AI_Marketing_Agent)**<br>Multi-agent system that automates social media content creation using LangGraph.<br><br>![Stack](https://img.shields.io/badge/Python-LangGraph-black) |
| **[AI File Analysis Agent](https://github.com/Manuele-T/Local-MCP-File-Analysis-Server)**<br>Agent-Tool system using Model Context Protocol (MCP) for local file I/O.<br><br>![Stack](https://img.shields.io/badge/Python-MCP-black) | **[AI News Digest](https://github.com/Manuele-T/N8N_AI_News)**<br>Self-hosted n8n workflow summarizing headlines via Azure OpenAI to Discord.<br><br>![Stack](https://img.shields.io/badge/n8n-Docker-black) |

---

### Archive

| Project | Description | Stack |
| :--- | :--- | :--- |
| **[Neon Breacher](https://github.com/Manuele-T/neon-breacher)** | Zero-asset retro arcade shooter with the React UI decoupled from the Canvas game loop. | `React` `TypeScript` `Canvas` |
| **[Slack Summariser (AWS)](https://github.com/Manuele-T/SlackSummariser)** | Cloud/serverless sibling of the local RAG version — daily summaries via Anthropic Claude 3 Sonnet on Bedrock. | `Lambda` `Bedrock` `EventBridge` |
| **[Recipes Chatbot](https://github.com/Manuele-T/Recipes_Chatbot)** | Conversational NLP interface exploring 500k+ recipes via Vertex AI. | `Python` `FastAPI` `React` |
| **[Java Task Tracker](https://github.com/Manuele-T/Java-Spring-Task-Tracker)** | Containerized backend demonstrating Spring Boot principles. | `Java` `Spring Boot` `Docker` |
| **[AgriLearn](https://github.com/Manuele-T/AgriLearn)** | Crop species & health classification using MobileNetV3 for Image Classification. | `Python` `TensorFlow` `Flask` |