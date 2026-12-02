# T00 · Answers

**Name:** Chai Jiun Ming
**Student ID:** Omitted from public practice copy.
**Course code:** BCS2044

## Question 1 · Environment check

```text
Python 3.14.10  (local interpreter path omitted)
  numpy       2.3.5
  pandas      3.0.1
  matplotlib  3.11.2
  seaborn     0.13.2
  sklearn     1.8.0
  dotenv      installed

AI laboratory environment is ready.
```

## Question 2 · Check results

```text
PASS  percept=('A', 'Dirty')  expected='Suck'  got='Suck'
PASS  percept=('A', 'Clean')  expected='Right'  got='Right'
PASS  percept=('B', 'Dirty')  expected='Suck'  got='Suck'
PASS  percept=('B', 'Clean')  expected='Left'  got='Left'

4 of 4 checks passed.
```

## Question 3 · Explain it

1. Why is this a simple reflex agent and not a model-based agent?

   It is a simple reflex agent because it chooses an action using only its current location and whether that square is dirty. It follows fixed rules and keeps no record of earlier observations.

2. A situation where the agent behaves badly, and the extra information that would fix it:

   If both squares are clean, it keeps moving back and forth. If it remembered the last known condition of each square, it could stop once it knew both were clean, assuming they stayed clean.

---

## AI use declaration

Tick one and describe briefly. Be honest: using AI is allowed, hiding it is not.

- [ ] I did not use any AI tool for this tutorial.
- [x] I used GitHub Copilot or another AI tool, as described below.

| Question | Tool | What I asked or accepted | What I changed or checked myself |
|---|---|---|---|
| 1 | GitHub Copilot and OpenAI Codex | Copilot helped set up Python and the virtual environment. Codex reran the readiness check and recorded the output. | I opened the project in VS Code and shared the setup result. |
| 2 | OpenAI Codex | Implemented the condition-action rules and ran the four official checks. | My own review of the function and the check results is pending. |
| 3 | OpenAI Codex | Drafted the explanation of the reflex rules and the limitation. | My own review and rewrite are pending. |
