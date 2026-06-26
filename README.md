# ⚽ Autonomous Football Journalist (AIFJ)

An agentic AI system that turns **real ESPN match data** into professional football match reports — then **fact-checks its own work** before showing you the result.

Pick a competition, load a recent game, choose the kind of article you want, and the agent handles the rest: fetching the data, building context, writing the report, and running a second-pass evaluation so you can see what it got right (or wrong).

> **Course:** SEN4018 — Agentic AI Project
> **Team:** Omar (data collection + prompt engineering) · Tarek (LangGraph orchestration + Gradio interface)

---

## The idea

Thousands of football matches finish every week, and match reports follow very predictable patterns — a perfect target for automation. The problem: a language model can write fluent prose, but it can also **confidently invent things that never happened** (a wrong score, a fake scorer). That's *hallucination*.

So the goal isn't just "make an AI write a match report." It's an agent that writes **only from real data**, then **reviews its own article** before publishing — a reporter and an editor in one system.

---

## How it works

A five-stage pipeline:
1. **Get the data** — pull a finished match from ESPN's public API.
2. **Build context** — tidy it into teams, scores, goals, cards, subs, and standings.
3. **Write the article** — an LLM drafts the report from that data only.
4. **Check itself** — a second LLM call grades the article against the source data.
5. **Show results** — the article and the evaluation report appear in a web app.

**In one sentence:** real data in → a fact-checked match report out.

---

## The evaluation (the key feature)

After the article is written, a **second LLM call acts as an editor**. It receives both the generated article *and* the original source data, and grades the article against the facts.

It's deliberately **lenient and match-focused** — it passes unless there's a clear, material factual error, and it doesn't punish good writing or style. It returns structured **JSON** with a pass/fail on six checks:

| Check | What it looks for |
|---|---|
| Factual correctness | Teams, result, and core facts match the source |
| Hallucination check | Nothing invented (no fake players, goals, or stats) |
| Score consistency | Full-time score is right; penalties/aggregate treated separately |
| Event consistency | Goals and key moments broadly match the source |
| Focus compliance | Article matches the focus the user chose |
| Writing quality | Rated poor → excellent (does **not** affect pass/fail) |

Every evaluation also includes a **summary paragraph** explaining the verdict, even when everything passes. This is what turns a "trust me" AI writer into a self-correcting one.

---

## Tech stack

| Layer | Technology | Role |
|---|---|---|
| Language | **Python** (Jupyter notebook) | The entire project |
| Data source | **ESPN public soccer API** | Scores, goals, cards, subs, standings |
| LLM | **LLaMA 3.3 70B** (Meta) | Writes the article + evaluates it |
| Inference | **Groq** (`llama-3.3-70b-versatile`) | Runs the model fast and free |
| Agent framework | **LangGraph** (on LangChain) | Wires the steps into one agent |
| Interface | **Gradio** | Pure-Python web UI |
| Hosting | **Hugging Face Spaces** | Deploys the app in the browser |
| Core libraries | `requests`, `json`, `datetime`, `getpass` | HTTP, parsing, dates, secure key entry |

> **Model vs. provider:** LLaMA 3.3 70B is the *model* (made by Meta); Groq is the *inference provider* that runs it. The same model is used for both writing and evaluation — only the prompt and temperature differ (0.6 to write, 0.2 to judge).

---

## Competitions supported

- **Big 5 Leagues** — Premier League, La Liga, Serie A, Bundesliga, Ligue 1 (adds league-table positions)
- **European Tournaments** — UEFA Champions League (adds two-leg aggregate score + who advanced)
- **World Cup** — FIFA World Cup Group Stage (adds live group standings + qualification stakes)

## Article focus options

Full Match Report · Star Player Performance · Key Match Moments · Tactical Analysis · Timeline Summary · Short News Summary

---

## How to run it

**1. Install dependencies**

```bash
pip install requests langchain langgraph groq gradio
```

**2. Get a free Groq API key**

Sign up at [console.groq.com](https://console.groq.com) and create an API key.

**3. Open `AIFJ.ipynb` and run all cells**

You'll be prompted to paste your Groq API key the first time (it's entered securely and not stored in the notebook).

**4. Use the Gradio UI**

- Choose a **Competition Category** (Big 5 Leagues, European Tournaments, or World Cup)
- Click **Load Latest 4 Completed Matches**
- Pick a match from the dropdown
- Select an **Article Focus**
- Click **Generate Article**

The article appears first, with the evaluation report directly underneath.

---

## Project structure
---

## Architecture notes

- **The LangGraph graph** (`build_football_graph`) defines the full agent flow: select league → load matches → fetch details → build context → add knockout/league context → detect standouts → generate → evaluate. The Gradio button runs these same steps directly in order, so the compiled graph demonstrates the agent structure while the UI executes the same logic.
- **`trafilatura` / `beautifulsoup4`** appear in early dependency lists from a planned scraping approach; the final version uses ESPN's structured JSON instead, so they aren't used.

## Limitations

- Relies on ESPN's **public, undocumented API** — it's free and needs no key, but ESPN could change it without notice.
- The evaluator reduces but does not fully eliminate hallucination; it catches clear factual errors, not every subtle one.
- No token limit is set on the LLM calls — the project relies on the model's defaults (128K context window).

---

## License

Educational project for SEN4018. Free to use and learn from.
