# T01 · Answers

**Name:** Chai Jiun Ming
**Student ID:** Omitted from public practice copy.
**Course code:** BCS2044

## Question 1 · PEAS for the smart irrigation controller

| PEAS | Your answer (at least two items each) |
|---|---|
| **P**erformance measure | Keep plants healthy and use as little water as possible. |
| **E**nvironment | Campus garden zones, the plants and soil in each zone, and the outdoor weather. |
| **A**ctuators | Independently controlled water valves for the different garden zones, such as the valve for zone A and the valve for zone B. |
| **S**ensors | Soil moisture readings for each zone and a weather forecast feed for expected rain. |

## Question 2 · Environment properties

| Property | Your choice | Reason (one line) |
|---|---|---|
| Fully or partially observable | Partially observable | Sensors only measure parts of the soil, and the forecast can be wrong. |
| Single or multi-agent | Single-agent | One controller decides how to water all the zones. |
| Deterministic or stochastic | Stochastic | The same watering action can have different results if rain or evaporation changes. |
| Episodic or sequential | Sequential | Watering now changes how wet the soil will be when the controller decides again. |
| Static or dynamic | Dynamic | Soil can dry out or get wetter from rain while the controller is deciding. |
| Discrete or continuous | Continuous | The valves switch on or off, but moisture and rainfall vary continuously. |

## Question 3 · Model-based agent

Paste the output of `check_model_based_agent.py`:

```text
PASS  Dirty square is cleaned
PASS  Moves on while B is unknown
PASS  Cleans A, moves, finds B clean, stops
PASS  Starts in B, cleans both, stops

4 of 4 checks passed.
```

In one or two sentences: what does the internal state let this agent do that the simple reflex agent in T00 cannot?

The model-based agent remembers the last known state of both squares. Once it knows A and B are clean, it can stop instead of moving back and forth like the T00 agent.

---

## AI use declaration

- [ ] I did not use any AI tool for this tutorial.
- [x] I used GitHub Copilot or another AI tool, as described below.

| Question | Tool | What I asked or accepted | What I changed or checked myself |
|---|---|---|---|
| 1–3 | OpenAI Codex | Drafted the PEAS table and environment reasons, implemented the vacuum agent, and ran the official tests. | Pending my review and revision in my own words. |
