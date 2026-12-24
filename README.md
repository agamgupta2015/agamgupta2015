<a name="top"></a>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=38&duration=2500&pause=100000&color=8B5CF6&center=true&vCenter=true&width=700&height=60&lines=Agam+Sharan+Gupta" alt="Agam Sharan Gupta" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=22D3EE&center=true&vCenter=true&width=700&height=36&lines=AI+Engineer+%2B+Frontend+Engineer;Building+RAG+pipelines+that+cite+their+sources;Wiring+LLMs+to+real+tools+with+MCP;Crafting+fast%2C+accessible+React+interfaces;Human-in-the-loop+by+default" alt="AI Engineer and Frontend Engineer — RAG, MCP, React, human-in-the-loop" />

<br/>

<a href="https://www.linkedin.com/in/agam-gupta-117660203"><img src="https://img.shields.io/badge/LinkedIn-%E2%86%97-8B5CF6?style=for-the-badge&labelColor=0D1117" alt="LinkedIn" /></a>
<a href="mailto:agamgupta2015@gmail.com"><img src="https://img.shields.io/badge/Email-%E2%86%97-8B5CF6?style=for-the-badge&labelColor=0D1117" alt="Email" /></a>
<a href="https://github.com/agamgupta2015"><img src="https://img.shields.io/badge/GitHub-%E2%86%97-8B5CF6?style=for-the-badge&labelColor=0D1117" alt="GitHub" /></a>

<br/><br/>

<samp><a href="#01--about">about</a> &nbsp;·&nbsp; <a href="#02--how-i-build">how i build</a> &nbsp;·&nbsp; <a href="#03--projects">projects</a> &nbsp;·&nbsp; <a href="#04--stack">stack</a> &nbsp;·&nbsp; <a href="#05--activity">activity</a></samp>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:8B5CF6,100:22D3EE&height=2" width="100%" alt="" />

## `01` — About

I design and ship AI products that have to work under real-world constraints, and the interfaces people use to trust them. My work covers **RAG pipelines, MCP tool-calling systems, agents and full-stack web applications**.

```ts
const agam = {
  role: ["AI Engineer", "Frontend Engineer"],
  buildsWith: {
    ai: ["RAG", "Agents", "MCP tool calling", "Structured output", "Human-in-the-loop"],
    frontend: ["React", "Next.js", "TypeScript", "Responsive + accessible UI"],
    backend: ["Python", "Node.js", "MongoDB", "Docker"],
  },
  principles: ["measurable", "explainable", "dependable"],
  currently: "shipping AI products people can actually trust",
} as const;
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:8B5CF6,100:22D3EE&height=2" width="100%" alt="" />

## `02` — How I build

```mermaid
flowchart LR
    U([User intent]) --> R[Retrieve context<br/>RAG]
    R --> L{{LLM reasoning}}
    L -->|needs a tool| T[MCP tools / APIs]
    T --> L
    L -->|draft ready| H[Human review]
    H --> UI([Clean, fast UI])

    classDef io fill:#8B5CF6,stroke:#8B5CF6,color:#fff
    classDef core fill:#0d1117,stroke:#22D3EE,color:#22D3EE
    class U,UI io
    class R,L,T,H core
```

<details>
<summary><samp>and on the frontend →</samp></summary>

<br/>

- **Streaming-first UI:** show tokens, tool calls and progress as they happen, never a blank spinner.
- **Explainable by design:** sources, confidence and "why" panels next to every AI answer.
- **Accessible:** semantic HTML, keyboard navigation, real contrast.
- **Fast:** server components, lazy loading, small bundles.

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:8B5CF6,100:22D3EE&height=2" width="100%" alt="" />

## `03` — Projects

<table>
<tr>
<td width="50%" valign="top">

#### <samp>01</samp> &nbsp;[WealthWise ↗](https://github.com/agamgupta2015/Wealth-Wise)

AI-assisted financial wellness and investment planning, with deterministic simulations, RAG and human-approved workflows.

<samp>Next.js · TypeScript · MongoDB · OpenAI · MCP</samp>

</td>
<td width="50%" valign="top">

#### <samp>02</samp> &nbsp;[ARIA ↗](https://github.com/agamgupta2015/prompt-hack)

Emergency-response assistant that turns noisy real-world signals into prioritised, actionable decisions.

<samp>Gemini · Structured Output · Decision Systems</samp>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### <samp>03</samp> &nbsp;[Email Triage Environment ↗](https://github.com/agamgupta2015/Meta-Hackthon)

Reinforcement-learning environment for inbox classification, routing, escalation and response drafting.

<samp>Python · OpenEnv · Docker · Deterministic Grading</samp>

</td>
<td width="50%" valign="top">

#### <samp>04</samp> &nbsp;[SafeQbit ↗](https://github.com/agamgupta2015/SafeQbit-v2)

A cybersecurity web app that <!-- say what it does in one line -->. &nbsp;[Live demo ↗](https://safe-qbit-v2.vercel.app)

<samp>React · Cybersecurity</samp>

</td>
</tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:8B5CF6,100:22D3EE&height=2" width="100%" alt="" />

## `04` — Stack

<table>
<tr>
<td><samp>ai + backend</samp></td>
<td><img src="https://skillicons.dev/icons?i=python,nodejs,mongodb,docker,linux,gcp&theme=dark" height="36" alt="Python, Node.js, MongoDB, Docker, Linux, Google Cloud" /></td>
</tr>
<tr>
<td><samp>frontend</samp></td>
<td><img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,tailwind,html,css,vite,figma,vercel&theme=dark" height="36" alt="TypeScript, JavaScript, React, Next.js, Tailwind, HTML, CSS, Vite, Figma, Vercel" /></td>
</tr>
<tr>
<td><samp>languages + tools</samp></td>
<td><img src="https://skillicons.dev/icons?i=cpp,git,github,vscode&theme=dark" height="36" alt="C++, Git, GitHub, VS Code" /></td>
</tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:8B5CF6,100:22D3EE&height=2" width="100%" alt="" />

## `05` — Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=agamgupta2015&show_icons=true&theme=transparent&hide_border=true&title_color=8B5CF6&icon_color=22D3EE&text_color=8B949E&rank_icon=github" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=agamgupta2015&layout=compact&theme=transparent&hide_border=true&title_color=8B5CF6&text_color=8B949E&langs_count=6" alt="Most-used languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=agamgupta2015&theme=transparent&hide_border=true&ring=8B5CF6&fire=22D3EE&currStreakLabel=22D3EE&currStreakNum=8B949E&sideNums=8B949E&sideLabels=8B949E&dates=8B949E" alt="Contribution streak" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=agamgupta2015&bg_color=00000000&color=8B949E&line=8B5CF6&point=22D3EE&area=true&area_color=8B5CF6&hide_border=true&hide_title=true" alt="Contribution activity graph" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/agamgupta2015/agamgupta2015/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/agamgupta2015/agamgupta2015/output/github-snake.svg" alt="Snake eating my contribution graph" />
  </picture>
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:8B5CF6,100:22D3EE&height=2" width="100%" alt="" />

<div align="center">

<img src="https://komarev.com/ghpvc/?username=agamgupta2015&style=flat-square&color=8b5cf6&label=profile+views&labelColor=0D1117" alt="Profile views" />

<samp><a href="#top">back to top ↑</a></samp>

</div>
