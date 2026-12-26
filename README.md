<div align="center">

<img src="./banner.svg" alt="Aastha Mahajan: Computer Engineering, AI/ML and backend" width="100%">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/aastha-mahajan-44375b326/)
[![Email](https://img.shields.io/badge/Email-say_hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mahajanaastha9172@gmail.com)

**Turning data into insights and ideas into working software.**

</div>

## 👋 About me

Computer Engineering student at Thapar Institute, from Amritsar. I enjoy building AI applications and the backends behind them, and I'm sharpening my DSA along the way.

## 🚀 Featured work

<table>
<tr>
<td width="50%" valign="top">

### 🩺 [CareStream](https://github.com/aasthamahajan19/carestream)
Real-time patient monitoring with live vitals, risk scoring and alerts.

`Flask` `Socket.IO` `Docker`

</td>
<td width="50%" valign="top">

### 💧 [INGRES AI Chatbot](https://github.com/aasthamahajan19/ingres-chatbot)
Ask questions about India's groundwater data in natural language.

`RAG` `LangChain` `Gemini`

**[▶ Try it live](https://ingres-chatbot-c9yq.onrender.com/)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛡️ [PatchForge AI](https://github.com/aasthamahajan19/patchforge-ai)
A multi-agent pipeline that reviews code for security issues and proposes fixes.

`Gemini` `React` `Python`

**[▶ Try it live](https://patchforge-ai.vercel.app/)**

</td>
<td width="50%" valign="top">

### 📰 Fake News Research
Detecting fake news and tracing likely sources with propagation graphs.

`Machine Learning` `Graphs`

</td>
</tr>
</table>

## 🕹️ Pick a door

<details>
<summary><b>🧪 More things I've built</b></summary>
<br>

| Project | What it does |
|---|---|
| AI Resume & JD Matcher | Compares resumes with job descriptions |
| Job-AI | Explores AI for job-related workflows |
| Binance Futures Bot | Market and limit orders on the Testnet |
| AQI Predictor | Predicts Air Quality Index |
| Emotion Detection | Detects emotions from input data |
| MediFlow | Organizes healthcare workflows |
| MalariaScope | Image-based malaria detection |

</details>

<details>
<summary><b>🧩 My DSA training ground</b></summary>
<br>

```mermaid
mindmap
  root((DSA))
    Structures
      Arrays
      Linked Lists
      Stacks and Queues
      Trees and Heaps
      Graphs
    Algorithms
      Sorting and Searching
      Greedy
      Recursion and Backtracking
      Dynamic Programming
```

</details>

<details>
<summary><b>🌱 What I'm learning now</b></summary>
<br>

NLP and intelligent systems · system design · deployment · cloud · open source

</details>

<details>
<summary><b>🤫 Do not open</b></summary>
<br>

You opened it. Good, curiosity is how bugs get found. I've debugged more `NaN` values than I care to admit.

</details>

## 🔍 Look under the hood

<details><summary><b>🩺 How CareStream raises an alert</b></summary>

```mermaid
flowchart LR
    A[Device reading] --> B[Ingest API] --> C[Risk rules] --> D{Vital got worse?}
    D -- Yes --> E[Alert the staff]
    C --> F[Live dashboard]
```
</details>

<details><summary><b>💧 How INGRES answers a question</b></summary>

```mermaid
flowchart LR
    A[CGWB reports] --> B[(ChromaDB)]
    Q[Your question] --> B
    B --> C[Gemini] --> D[Answer with sources]
```
</details>

<details><summary><b>🛡️ How PatchForge handles code</b></summary>

```mermaid
flowchart LR
    A[Developer agent] --> B[Auditor agent] --> C[Patcher agent] --> D[Git agent]
```
</details>

## 🧭 Who's visiting?

<details><summary><b>👩‍💼 I'm a recruiter</b></summary><br>

Start with the <a href="https://patchforge-ai.vercel.app/">PatchForge demo</a>, then connect on <a href="https://www.linkedin.com/in/aastha-mahajan-44375b326/">LinkedIn</a>.
</details>

<details><summary><b>👩‍💻 I'm a developer</b></summary><br>

Read the <a href="https://github.com/aasthamahajan19/carestream">CareStream code</a> and tell me what you'd improve.
</details>

<details><summary><b>👀 I'm just curious</b></summary><br>

Ask the <a href="https://ingres-chatbot-c9yq.onrender.com/">groundwater chatbot</a> something. It may take a moment to wake up.
</details>

## 🎮 Play a round

**Can you spot the bug?**

```python
def add_reading(value, history=[]):
    history.append(value)
    return history
```

<details><summary>🅰️ <code>append</code> returns nothing</summary><br>❌ True, but the function returns <code>history</code>, so that's fine. Try another.</details>
<details><summary>🅱️ The default list is shared between calls</summary><br>✅ Correct! Use <code>history=None</code> and create the list inside the function.</details>
<details><summary>🅲 <code>value</code> has no type hint</summary><br>❌ Nice to have, but not a bug. Try another.</details>

**What does <code>0.1 + 0.2 == 0.3</code> return in Python?**

<details><summary>Reveal the answer</summary><br><code>False</code>. Floating-point numbers aren't exact, so use <code>math.isclose()</code>.</details>

## 🗺️ How I build

```mermaid
flowchart LR
    A[💡 Idea] --> B[🔍 Research] --> C[🧠 Design] --> D[💻 Build] --> E{🧪 Works?}
    E -- No --> F[🐛 Debug] --> D
    E -- Yes --> G[🚀 Ship]
```

## 💬 Leave your mark

[![Say hi](https://img.shields.io/badge/👋_Sign_my_guestbook-open_an_issue-8b5cf6?style=for-the-badge)](https://github.com/aasthamahajan19/aasthamahajan19/issues/new?title=Hi+Aastha!&body=Tell+me+what+you+are+building)
[![Idea](https://img.shields.io/badge/💡_Suggest_a_project-share_an_idea-f59e0b?style=for-the-badge)](https://github.com/aasthamahajan19/aasthamahajan19/issues/new?title=Project+idea:&body=What+problem+should+it+solve)

## 🛠️ Toolbox

<p align="center">
<img src="https://skillicons.dev/icons?i=python,cpp,java,js,flask,fastapi,postgres,mysql,pytorch,tensorflow,sklearn,git,github,docker,vscode&perline=8" alt="Python, C++, Java, JavaScript, Flask, FastAPI, PostgreSQL, MySQL, PyTorch, TensorFlow, scikit-learn, Git, GitHub, Docker, VS Code">
</p>

## 🐍 Watch my commits get eaten

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aasthamahajan19/aasthamahajan19/output/github-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/aasthamahajan19/aasthamahajan19/output/github-snake.svg" alt="GitHub contribution snake" width="100%">
</picture>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=aasthamahajan19&theme=tokyo-night&hide_border=true&area=true" alt="Contribution activity graph" width="100%">

**Don't just learn it. Build it.** ⚡
</div>
