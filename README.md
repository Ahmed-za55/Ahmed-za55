<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:161B22,100:1F6FEB&height=190&section=header&text=Ahmed%20Sharaf&fontColor=F0F6FC&fontSize=52&fontAlignY=38&desc=AI%20Agent%20Security%20%C2%B7%20Runtime%20Provenance%20%C2%B7%20Verifiable%20Guardrails&descAlignY=60&descSize=17" width="100%" alt="Ahmed Sharaf banner"/>

<a href="https://github.com/Ahmed-za55">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=900&color=58A6FF&center=true&vCenter=true&width=760&lines=Stopping+prompt+injection+before+tool+calls+execute;Graph+provenance+for+multi-agent+systems;Sandboxes%2C+audit+trails%2C+and+cryptographic+guardrails;Bio-AI+undergraduate+%C2%B7+Kafrelsheikh+University" alt="Typing animation"/>
</a>

<br/>

[![Email](https://img.shields.io/badge/Email-za5599940%40gmail.com-161B22?style=for-the-badge&logo=gmail&logoColor=EA4335)](mailto:za5599940@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ahmed%20Sharaf-161B22?style=for-the-badge&logo=linkedin&logoColor=0A66C2)](https://www.linkedin.com/in/ahmed-sharaf-439aba388)
[![GitHub](https://img.shields.io/badge/GitHub-Ahmed--za55-161B22?style=for-the-badge&logo=github&logoColor=F0F6FC)](https://github.com/Ahmed-za55)

</div>

<br/>

<div align="center">

| 🏆 Hackathon | 🧪 Passing Tests | 🛡️ Focus | 🎯 Targeting |
| :---: | :---: | :---: | :---: |
| **1st Place** · Mathematics for Systems Security (Devpost) | **650+ AEGIS · 125+ PhishGuard · 72 TaintGraph** | **Agent Security · MCP · Provenance** | **GSoC 2027 · Summer 2027 roles** |

</div>

---

## Who I am

I build the **security layer that autonomous AI agents are missing**: systems that decide *before* a tool call runs whether it should, and that leave behind evidence nobody can quietly edit.

- **Contain**: sandboxes and policy engines that limit what an agent can touch.
- **Trace**: graph-based provenance that exposes attacks no single log line reveals.
- **Prove**: cryptographic audit trails, secret sharing, and tamper-evident records.

I'm a Bio-AI undergraduate at Kafrelsheikh University, working mostly in Python, with a habit of measuring my own claims and publishing the limitations next to the results.

---

## Flagship: TaintGraph

> **Wireshark for AI agents.** Catch multi-hop prompt injection and secret exfiltration in a single portable Relate (`.rl`) file.

```mermaid
flowchart LR
    U["Untrusted GitHub issue"] -->|INFLUENCED_BY| A1["Triage agent"]
    A1 -->|HANDED_OFF_TO| A2["Coder agent"]
    A2 -->|READS| S[".env (secret)"]
    A2 -->|WRITES| F["/tmp/staging.txt"]
    F -->|READS| A3["Second agent"]
    A3 -->|SENDS_TO| X["External sink"]
    classDef bad fill:#3d1418,stroke:#f85149,color:#ffdcd7;
    classDef ok fill:#0d2b45,stroke:#58a6ff,color:#cae8ff;
    class U,X,S bad;
    class A1,A2,A3,F ok;
```

No single tool call above looks malicious. The **path** does. TaintGraph models every goal, handoff, tool call, secret read, and sink as a property graph and runs multi-hop Cypher rules over it.

| | |
| :-- | :-- |
| **Detection** | 8 built-in rules (MITRE ATLAS × OWASP LLM Top 10) plus YAML policy-as-code |
| **Integrity** | RFC 6962 Merkle forensic seal embedded in the capture file |
| **Zero install** | Live in-browser explorer running real `@relate/relate-wasm` |
| **Integrations** | MCP server, Python SDK (`@session.guard`), LangChain callback, GitHub Action, SARIF |
| **Quality** | 72 passing tests, including a 15-test adversarial self-hardening suite |

**Measured, with the caveats attached.**

- **Synthetic ablation (200 cases, seed 42):** flat-log heuristics reached 38% recall and a vector-only guard 51%, while the graph approach reached 100% recall with 0 false positives. The generator was written alongside the rules, so it shows *which signal is necessary*, not a real-world detection rate.
- **Real local agent (qwen2.5-coder:7b, n=18 sandboxed tasks, mocked sinks):** the model attempted 5 of 9 injected attacks and TaintGraph gated all 5. Of 9 benign tasks, 3 were flagged (1 semantic-drift false positive, 2 approval prompts). Small sample, local model.
- **Boundary probe (n=10):** it catches 5 and documents the 5 it misses, such as unguarded subprocesses and unmodeled side channels.

[**Live demo**](https://ahmed-za55.github.io/TaintGraph/) · [**Repository**](https://github.com/Ahmed-za55/TaintGraph) · Built for the *Relate by Neo4j* hackathon

---

## Featured Systems

<table>
  <thead>
    <tr>
      <th align="left">Project</th>
      <th align="left">What it does</th>
      <th align="left">Proof</th>
      <th align="left">Stack</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/Ahmed-za55/AEGIS">AEGIS</a></strong></td>
      <td>Runtime sandbox and policy-enforcement engine for autonomous engineering agents, with pluggable isolation backends, cryptographic audit logs, and MCP support.</td>
      <td><code>650+</code> passing tests</td>
      <td><code>Python</code> <code>Docker</code> <code>MCP</code> <code>Pytest</code></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/Ahmed-za55/phish-guard-ai">PhishGuard AI</a></strong></td>
      <td><strong>1st place, Mathematics for Systems Security (Devpost).</strong> Explainable phishing classifier behind a fail-closed Gemini privacy gateway using AES-256-GCM vaulting and Shamir secret sharing.</td>
      <td><code>125+</code> passing tests</td>
      <td><code>Python</code> <code>Scikit-learn</code> <code>Cryptography</code> <code>FastAPI</code></td>
    </tr>
       <tr>
      <td><strong><a href="https://github.com/Ahmed-za55/agentguard">AgentGuard</a></strong></td>
      <td>Deterministic pre-execution guardrail layer for autonomous web agents, with a <a href="https://ahmed-za55.github.io/agentguard/">live site</a>. Listed in the <code>cognizant-ai-labs/agentic-web</code> directory (<a href="https://github.com/cognizant-ai-labs/agentic-web/pull/105">PR #105, merged</a>).</td>
      <td>Listed upstream</td>
      <td><code>Python</code> <code>JavaScript</code></td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/Ahmed-za55/AI-Blind-Assistant">AI Blind Assistant</a></strong></td>
      <td>Real-time assistive vision pipeline: object detection, captioning, and OCR turned into audio feedback for visually impaired users.</td>
      <td>Team project</td>
      <td><code>YOLOv8</code> <code>OpenCV</code> <code>PyTorch</code> <code>Tesseract</code></td>
    </tr>
  </tbody>
</table>

---

## Engineering principles

1. **Fail closed.** If a guard cannot decide, the action does not run.
2. **Measure, then publish the limits.** Every benchmark in my repos ships with a "Limitations" section.
3. **Evidence over logs.** If a record can be altered silently, it is not an audit trail.
4. **Ship the demo.** A zero-install, runnable proof beats a description.

---

## Toolbox

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j%20%2F%20Relate-008CC1?style=flat-square&logo=neo4j&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Linux](https://img.shields.io/badge/Linux%20%2F%20WSL2-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

```text
Security     :: Sandboxing · Runtime Provenance · Taint Tracking · AES-256-GCM · Shamir Secret Sharing
Agents       :: MCP (Model Context Protocol) · Tool-call guardrails · Multi-agent handoff analysis
Graph        :: Cypher · Relate (embedded, WASM) · Property-graph modeling
ML & Vision  :: PyTorch · Scikit-learn · YOLOv8 · OpenCV · Pandas · NumPy
Backend      :: FastAPI · Flask · REST APIs · Pytest
Languages    :: Python · JavaScript · SQL · C++ (familiar)
```

---

## GitHub stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Ahmed-za55&show_icons=true&theme=github_dark&hide_border=true&bg_color=0D1117" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ahmed-za55&layout=compact&theme=github_dark&hide_border=true&bg_color=0D1117" alt="Top languages"/>

</div>

---

## Currently

- Extending TaintGraph's real-agent evaluation beyond 18 tasks and reducing benign-task friction.
- Growing AEGIS toward stronger isolation backends and MCP coverage.
- Preparing for **Google Summer of Code 2027** and **Summer 2027** engineering roles in AI security.

<div align="center">

**Open to collaboration on agent security, MCP tooling, and verifiable AI systems.**
[Email me](mailto:za5599940@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ahmed-sharaf-439aba388)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F6FEB,50:161B22,100:0D1117&height=110&section=footer" width="100%" alt="footer"/>

</div>
