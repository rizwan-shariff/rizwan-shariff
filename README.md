<!-- Vibrant Animated Header -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:121212,50:78350F,100:FFA116&height=210&section=header&text=Rizwan%20Shariff%20S%20M&fontSize=52&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=B.E.%20CSE%20%20%E2%80%A2%20C%2B%2B%20%7C%20Java%20%7C%20Rust%20%7C%20Node.js%20%7C%20RAG%20%7C%20Workflows&descAlignY=60&descSize=16" width="100%" alt="Header Banner" />

<a href="https://github.com/rizwan-shariff">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=900&color=FFA116&center=true&vCenter=true&width=720&lines=C%2B%2B+and+Java+Core+%E2%80%A2+DSA+and+Problem+Solving;Backend+Engineering+with+Node.js+and+Python;Building+RAG+Pipelines+and+Automated+Workflows;Pursuing+B.E.+in+CSE+at+NIE+Mysuru" alt="Typing Animation" />
</a>

<br/><br/>

<p align="center">
  <a href="https://www.linkedin.com/in/rizwanshariffsm/" target="_blank">
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linkedin/linkedin-original.svg" width="36" height="36" alt="LinkedIn" />
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://leetcode.com/u/3GasfAhrSD/" target="_blank">
    <img src="https://cdn.simpleicons.org/leetcode/FFA116" width="36" height="36" alt="LeetCode" />
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="mailto:rizwanshariffsm07@gmail.com">
    <img src="https://cdn.simpleicons.org/gmail/EA4335" width="36" height="36" alt="Email" />
  </a>
</p>

</div>

---

Computer Science undergraduate focused on algorithmic problem-solving, systems fundamentals, and building practical backend and AI-driven applications. Interested in clean architecture, automated workflows, and shipping tools that solve real-world problems.

### Tech Stack

<div align="center">

**Core Languages**

<p>
  <img src="https://skillicons.dev/icons?i=cpp,java,rust,py,ts,js,postgres&theme=dark" alt="Core Languages" />
</p>

**Backend, DevOps & Workflows**

<p>
  <img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,docker,githubactions,git,linux&theme=dark" alt="Backend and Tools" />
</p>

<p>
  <img src="https://img.shields.io/badge/RAG_Pipelines-1A1A1A?style=for-the-badge&logo=openai&logoColor=FFA116" alt="RAG Pipelines" />
  <img src="https://img.shields.io/badge/Agentic_Workflows-1A1A1A?style=for-the-badge&logo=langchain&logoColor=00B8A3" alt="Agentic Workflows" />
</p>

</div>

---

### Featured Projects

<table>
<tr>
<td width="50%" valign="top">

#### [ast-trim](https://github.com/rizwan-shariff/ast-trim)
AST-aware context compressor for LLM token budgets. Parses a repository with `tree-sitter`, builds an import/symbol dependency graph, and compresses code to fit an exact `--max-tokens` budget by keeping targets intact and collapsing dependencies to signatures + docstrings. Ships as a CLI and a stdio MCP server.

**Claims**
- Rendered output **never exceeds** the requested `--max-tokens` budget
- **Zero `unwrap`/`expect`** in production code; typed errors via `thiserror`
- Parses **Rust, Python, TypeScript, and TSX**
- Exposes `compress_repo` over **MCP (JSON-RPC 2.0)** alongside `compress`, `mcp`, `analyze`, and `languages` CLI subcommands

<a href="https://github.com/rizwan-shariff/ast-trim">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api/pin/?username=rizwan-shariff&repo=ast-trim&bg_color=141414&title_color=FFA116&icon_color=00B8A3&text_color=EFF1F6&border_color=2E2E2E" alt="ast-trim" />
</a>

</td>
<td width="50%" valign="top">

#### [Payment Ledger](https://github.com/rizwan-shariff/payment_ledger)
Crash-safe, idempotent payment ledger backend built with Java 25, Spring Boot 4.2.1, and PostgreSQL 18. Money is stored as integer paise (`BIGINT` / `long`) — no floating point or decimals are ever used for money.

**Claims**
- **Five checked invariants:** zero-sum ledger, balance = sum of entries, no negative normal accounts, one idempotency key = at most one transfer, exactly two entries per transfer
- **Idempotent & crash-safe:** DB-backed `Idempotency-Key`; replays return the stored response with `Idempotent-Replayed: true`
- **Deadlock-free concurrency:** row locks taken in ascending account order; safe across multiple app instances
- **Measured:** 23/23 tests passing; k6 (50 VUs, 60 s) ran 16,530 transfers at 100% success and 0% errors; crash test matched 2,390/2,390 successful keys to transfers with 0 invariant violations

<a href="https://github.com/rizwan-shariff/payment_ledger">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api/pin/?username=rizwan-shariff&repo=payment_ledger&bg_color=141414&title_color=FFA116&icon_color=00B8A3&text_color=EFF1F6&border_color=2E2E2E" alt="Payment Ledger" />
</a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Class Radar](https://github.com/rizwan-shariff/Class-Radar)
Classroom and schedule tracking utility built for students.

<a href="https://github.com/rizwan-shariff/Class-Radar">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api/pin/?username=rizwan-shariff&repo=Class-Radar&bg_color=141414&title_color=FFA116&icon_color=00B8A3&text_color=EFF1F6&border_color=2E2E2E" alt="Class Radar" />
</a>

</td>
<td width="50%" valign="top">

#### [AI Interview Simulator](https://github.com/rizwan-shariff/AI-Interview-Simulator)
Mock interview platform using LLMs to simulate technical rounds and generate structured feedback.

<a href="https://github.com/rizwan-shariff/AI-Interview-Simulator">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api/pin/?username=rizwan-shariff&repo=AI-Interview-Simulator&bg_color=141414&title_color=FFA116&icon_color=00B8A3&text_color=EFF1F6&border_color=2E2E2E" alt="AI Interview Simulator" />
</a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [SIH Team Kavach](https://github.com/rizwan-shariff/SIH-Team-Kavach)
Smart India Hackathon project built with a team to solve a real-world problem statement.

<a href="https://github.com/rizwan-shariff/SIH-Team-Kavach">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api/pin/?username=rizwan-shariff&repo=SIH-Team-Kavach&bg_color=141414&title_color=FFA116&icon_color=00B8A3&text_color=EFF1F6&border_color=2E2E2E" alt="SIH Team Kavach" />
</a>

</td>
<td width="50%" valign="top">

#### Highlights &amp; Achievements

- **Smart India Hackathon** — Built *Team Kavach* with a team for SIH.
- **DSA &amp; Problem Solving** — Consistent practice in C++ and Java on [LeetCode](https://leetcode.com/u/3GasfAhrSD/).
- **Applied AI &amp; Systems** — Building RAG pipelines, workflow automations, and practical student tools.

</td>
</tr>
</table>

---

### LeetCode Heatmap & Activity Snake

<div align="center">
  <a href="https://leetcode.com/u/3GasfAhrSD/">
    <img src="https://leetcard.jacoblin.cool/3GasfAhrSD?theme=dark&font=JetBrains%20Mono" alt="LeetCode Stats and Heatmap" />
  </a>
</div>

<br/>

<div align="center">
  <a href="https://leetcode.com/u/3GasfAhrSD/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rizwan-shariff/rizwan-shariff/output/leetcode-snake-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rizwan-shariff/rizwan-shariff/output/leetcode-snake.svg" />
      <img alt="LeetCode snake animation" src="https://raw.githubusercontent.com/rizwan-shariff/rizwan-shariff/output/leetcode-snake.svg" />
    </picture>
  </a>
</div>

---

<details open>
<summary><strong>GitHub Stats</strong> (click to collapse)</summary>
<br/>

<div align="center">
  <img height="175" src="https://github-readme-stats-eight-theta.vercel.app/api?username=rizwan-shariff&show_icons=true&bg_color=141414&title_color=FFA116&icon_color=00B8A3&text_color=EFF1F6&border_color=2E2E2E&count_private=true" alt="GitHub Stats" />
  <img height="175" src="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=rizwan-shariff&layout=compact&langs_count=6&hide=jupyter%20notebook&bg_color=141414&title_color=FFA116&text_color=EFF1F6&border_color=2E2E2E" alt="Top Languages" />
</div>

<br/>

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=rizwan-shariff&background=141414&border=2E2E2E&ring=FFA116&fire=FF375F&currStreakLabel=FFA116&sideLabels=EFF1F6&currStreakNum=EFF1F6&sideNums=EFF1F6&dates=9CA3AF" alt="GitHub Streak" />
</div>

</details>

<br/>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFA116,50:78350F,100:121212&height=90&section=footer" width="100%" alt="Footer Wave" />
</div>
