<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=2600&pause=900&color=7EE787&center=true&vCenter=true&width=640&lines=hey%2C+I'm+Rahul+%F0%9F%91%8B;I+build+fast%2C+reliable+AI+%2B+backend+systems;currently+wrangling+robot+data+%40+DeepMind;powered+by+coffee.+debugged+by+more+coffee." alt="hey, I'm Rahul - I build fast, reliable AI + backend systems" />

<br/>

<img src="assets/terminal.svg" alt="terminal: whoami → Rahul Challa, software engineer" width="100%" />

<br/><br/>

[![site](https://img.shields.io/badge/rahulchalla.com-0a0a0d?style=flat-square&logo=googlechrome&logoColor=7EE787)](https://rahulchalla.com)
[![linkedin](https://img.shields.io/badge/LinkedIn-0a0a0d?style=flat-square&logo=linkedin&logoColor=58A6FF)](https://www.linkedin.com/in/rahulchalla13/)
[![email](https://img.shields.io/badge/say_hi-0a0a0d?style=flat-square&logo=gmail&logoColor=FFA657)](mailto:mail@rahulchalla.com)
![views](https://komarev.com/ghpvc/?username=rahul-challa&style=flat-square&color=0a0a0d&label=visitors)

</div>

---

### 🕹️ choose your path

<details>
<summary><b>💼 &nbsp;I'm hiring</b></summary>
<br/>

> **TL;DR** — Software engineer in the SF Bay Area. Backend, distributed systems and AI infra. M.S. CS from UC Riverside.
>
> Right now I'm a Robotics Data Engineer, Physical AI at **Google DeepMind** (contract via Adecco). I deployed the ML model that flags bad robot data before human QA, and built tools that raised throughput by 8% and cut robot downtime by 10%. Before that I shipped a multi-LLM backend at 630+ tokens/sec for Saayam for All, and taught CPUs to tune themselves with reinforcement learning at UCR.
>
> The full story (with all the numbers) lives at **[rahulchalla.com](https://rahulchalla.com)**.

</details>

<details>
<summary><b>👩‍💻 &nbsp;I'm a dev, show me code</b></summary>
<br/>

Scroll down to **side quests** 👇 — or, if you write LaTeX in VS Code, go grab **[TexMex](https://marketplace.visualstudio.com/items?itemName=RahulChalla.texmex)**. Live preview, no LaTeX to install. 1,200+ installs and a 5.0 rating, so it's probably fine. 😄

</details>

<details>
<summary><b>☕ &nbsp;I'm just here for the vibes</b></summary>
<br/>

When I'm not at a keyboard I'm making art, experimenting in the kitchen, or on a slightly-too-serious quest for the perfect cup of coffee. Recommendations welcome.

</details>

<details>
<summary><b>🎲 &nbsp;surprise me</b></summary>
<br/>

```text
fun fact #1  I once rewrote Python UDFs into Apache Sedona and a 91% latency drop fell out
fun fact #2  my Raft cluster survived 229 node crashes and 196 network cuts without losing its story
fun fact #3  my RL model can guess an unknown CPU's config ~90% of the time
fun fact #4  I built a real-time sign-language translator that hits 98% accuracy
```

</details>

---

### 🧙 character sheet

```yaml
name:      Rahul Challa
class:     Backend Mage (subclass: AI Infra)
location:  SF Bay Area
level:     M.S. Computer Science · UC Riverside
equipped:  [Python, Java, Go, TypeScript, JavaScript, C++, SQL]
passives:
  - turns "it's slow" into "it's sub-500ms"
  - reads logs for fun (mostly)
  - asks "how far can it scale?" about everything
weakness:  a good espresso menu
```

---

### 🗺️ side quests

<table>
<tr>
<td width="50%" valign="top">

**🗃️ SchemaAgent**<br/>
<sub>Feed it a messy CSV, SQL dump or PDF, get a PostgreSQL migration back. Masks the personal data it detects, flags 20+ data-quality issues at 27,000+ rows/sec, and cites the exact row or page when you ask it questions.</sub>

<sub><a href="https://rahulchalla.com/schemaagent/"><b>try the live demo →</b></a> · <a href="https://github.com/rahul-challa/schemaagent">code</a></sub>

<sub>`Python` `FastAPI` `PostgreSQL` `pgvector` `React`</sub>

</td>
<td width="50%" valign="top">

**🔥 Wildfire Twin**<br/>
<sub>A live map of California fires and what the wind could push them toward. Start your own fire and see which of 31K+ hospitals, schools and stations are in its path. Began as a Kafka → Spark → Sedona pipeline, where I cut P95 latency by 91%.</sub>

<sub><a href="https://rahulchalla.com/wild-fire-twin/"><b>try the live demo →</b></a> · <a href="https://github.com/rahul-challa/wild-fire-twin">code</a></sub>

<sub>`Kafka` `Spark` `Sedona` `TypeScript`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🔍 AgentTrace**<br/>
<sub>Flight recorder for LLM apps. A drop-in proxy that tracks cost, latency and fallbacks across OpenAI and Anthropic APIs, then lets you replay the calls that went wrong. Adds about 2 ms.</sub>

<sub><a href="https://rahulchalla.com/agent-trace/"><b>try the live demo →</b></a> · <a href="https://github.com/rahul-challa/agent-trace">code</a></sub>

<sub>`Python` `FastAPI` `PostgreSQL` `Docker`</sub>

</td>
<td width="50%" valign="top">

**📝 TexMex**<br/>
<sub>A LaTeX editor that lives inside VS Code. Typesets as you type and sets up its own engine, so there is no LaTeX to install.</sub>

<sub><a href="https://rahulchalla.com/TexMex/"><b>see the website →</b></a> · <a href="https://marketplace.visualstudio.com/items?itemName=RahulChalla.texmex">marketplace</a></sub>

<sub>`TypeScript` `Node.js` `PDF.js` · **1,200+ installs**</sub>

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**🗳️ Raft KV Store**<br/>
<sub>A distributed key-value store with Raft consensus written from scratch. Crash the leader in your browser and watch the other nodes elect a new one. Median recovery on a 5-node cluster: 172 ms.</sub>

<sub><a href="https://rahulchalla.com/Raft-KV-Store/"><b>try the live demo →</b></a> · <a href="https://github.com/rahul-challa/Raft-KV-Store">code</a></sub>

<sub>`Go` `gRPC` `Protocol Buffers` `WebAssembly`</sub>

</td>
</tr>
</table>

<p align="center"><sub>more quests at <a href="https://rahulchalla.com">rahulchalla.com</a> →</sub></p>

---

### 🎒 inventory

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,go,ts,js,cpp,pytorch,sklearn,opencv&perline=9" alt="languages and ML" /><br/>
  <img src="https://skillicons.dev/icons?i=fastapi,flask,spring,nodejs,postgres,redis,kafka,react,tailwind&perline=9" alt="backend and data" /><br/>
  <img src="https://skillicons.dev/icons?i=docker,aws,gcp,githubactions,linux,git,prometheus,vscode,latex&perline=9" alt="infra and tools" />
</p>

---

### 🏆 achievements unlocked

<p align="center">
🥉 <b>Top 3</b> UCRPC '24 &nbsp;·&nbsp; 🎓 <b>HEST Scholar</b> '25 &nbsp;·&nbsp; 🔟 <b>Top 10</b> Byte Verse '23 &nbsp;·&nbsp; 🔟 <b>Top 10</b> Xperiments '22 &nbsp;·&nbsp; ☁️ <b>Google Cloud Facilitator</b> '22
</p>

---

### 🐍 a snake is eating my commits

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rahul-challa/rahul-challa/output/github-snake-dark.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/rahul-challa/rahul-challa/output/github-snake.svg" width="100%" />
  </picture>
</p>

---

<div align="center">

**Want to build something fast together?** → [rahulchalla.com](https://rahulchalla.com) · [LinkedIn](https://www.linkedin.com/in/rahulchalla13/) · [email](mailto:mail@rahulchalla.com)

<sub>powered by coffee ☕ · debugged by more coffee</sub>

</div>
