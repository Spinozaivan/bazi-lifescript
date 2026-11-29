# 命书 · LifeScript

**A falsifiable framework for reading BaZi (Four Pillars of Destiny) — not another horoscope generator.**

[中文说明](README.zh-CN.md) · [方法论总览](#pipeline) · [直接上手](#quick-start)

![cover](assets/cover.svg)

![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)
![Docs](https://img.shields.io/badge/docs-中文%20%26%20English-blue)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

---

## Why this exists

The problem with most destiny readings is not accuracy. It is that **they cannot be wrong**.

A typical reading goes: *you look gentle but are stubborn inside; early years were bumpy; midlife brings a turning point; watch your stomach and your mood.* Everyone nods. This is the Barnum effect — the vaguer the statement, the higher the apparent hit rate, and the closer the information content gets to zero.

This project does the opposite: **write conclusions so they can fail.**

- Not "midlife brings a turning point", but "in the 2nd–3rd year after this decade pillar starts, the Officer star is clashed and the Resource star is checked — job identity changes involuntarily, toward administrative or institutional work."
- Not "watch your health", but "this decade runs hot and dry, metal and water are suppressed; lungs and skin are the weak links, with acute episodes clustering in years that double-clash the month branch."
- Every claim carries its **basis** (which pillar, which Ten God, which decade) and a **confidence grade** (verifiable / tendency / image).

A prediction that can be embarrassed is the only one worth reviewing. That is the whole premise.

## Three rules

**1. Chart first, talk second.**
Pillars, Ten Gods, strength, structure, useful god, decade cycles — every step leaves a trace that can be re-checked. No skipping the chart to jump to conclusions.

**2. Grade every layer.**
A single chart can produce both high-certainty structural judgments (day-master strength, structure type) and low-certainty image-based ones ("a move this year"). Presenting both in the same voice is the most common dishonesty in this field.

**3. Check the past before selling the future.**
The reader supplies 3–8 dated life events (school, first job, relocation, marriage, illness, family loss). The model predicts them **blind** — year range and event type only, no explanation. You compare, then attribute. This is the only way to turn after-the-fact storytelling into before-the-fact judgment.

## What this is not

- **Not a scientific prediction.** BaZi is a traditional symbolic system. This repo studies its inference rules and expressive form; it does not claim physical causality.
- **Not a personality test or life advice.** It offers a *narrative structure*: putting scattered experience onto a timeline with explicit causal hypotheses, for you to check yourself.
- **Not a substitute for medical, legal, financial, or reproductive decisions.**
- **No fear-based verdicts.** Anything touching illness, death, or injury is downgraded to a tendency warning with actionable response, never a sentence.

## Pipeline

```
input      birth date/time (Gregorian or lunar) · sex · birth longitude · current year
   │
chart      true solar time → four pillars → hidden stems → Ten Gods → void/embryo/palace
   │
structure  strength (season / support / root) → structure type (month command, three palaces)
   │        → useful god (support, bridge, climate, follow) → Lu-Ma orientation (first decade sets tier)
   │
reading    Ten Gods configuration → six relations (palace + star) → shensha (modifier only)
   │
timeline   decade pillars (10y) → annual pillars (1y) → trigger nodes (clash, combine, repeat)
   │
backtest   blind prediction of past events → fill-in comparison → attribution → model revision
   │
report     chart summary / structure / six dimensions / phases / event anchors / risks & direction
```

## Repository map

| Path | What it is |
|---|---|
| [`docs/01-理论源流.md`](docs/01-理论源流.md) | Source lineage, what is backbone and what is only cross-reference |
| [`docs/02-排盘与推运规则.md`](docs/02-排盘与推运规则.md) | Pillars, solar-time correction, decade direction and starting age |
| [`docs/03-分析流程.md`](docs/03-分析流程.md) | The ten-step method, with criteria and common errors per step |
| [`docs/04-校验与置信度.md`](docs/04-校验与置信度.md) | Barnum defense, A/B/C grading, hit-rate accounting, forward sealing |
| [`docs/05-伦理边界.md`](docs/05-伦理边界.md) | Privacy, restraint in verdicts, paid use and distribution |
| [`prompts/01-个人人生剧本分析.md`](prompts/01-个人人生剧本分析.md) | The main prompt — copy and use |
| [`prompts/02-事件回测校准.md`](prompts/02-事件回测校准.md) | Blind test and attribution pass |
| [`prompts/03-快速版.md`](prompts/03-快速版.md) | 15-minute structural read |
| [`templates/输入信息表.md`](templates/输入信息表.md) | Fill this in first; it prevents most charting errors |
| [`templates/事件锚点表.csv`](templates/事件锚点表.csv) | Event log format for backtesting |
| [`examples/输出样例.md`](examples/输出样例.md) | Report shape and tone (synthetic chart, not a real person) |

The documents are written in Chinese. The prompt files are copy-ready and work with any long-context model; an English prompt pack is on the roadmap — issues and PRs welcome.

## Quick start

1. Open [`templates/输入信息表.md`](templates/输入信息表.md) and fill in the birth data. **Longitude and time zone are mandatory** — half an hour of solar-time error flips the hour pillar, and the whole chart with it.
2. Copy the full text of [`prompts/01-个人人生剧本分析.md`](prompts/01-个人人生剧本分析.md), append your filled table, and hand it to a long-context model.
3. Read only the "event anchors" section first. Mark each one: hit / partial / miss / cannot judge.
4. Log the results into [`templates/事件锚点表.csv`](templates/事件锚点表.csv), then run [`prompts/02-事件回测校准.md`](prompts/02-事件回测校准.md) for attribution and correction.
5. Only the corrected version is worth using to discuss the future.

## The nine-part report

| # | Section | Question it answers |
|---|---|---|
| 1 | Chart summary | Pillars, hidden stems, Ten Gods, decade sequence, in one screen |
| 2 | Structure | Day-master strength, structure type, element distribution, climate, favorable/unfavorable |
| 3 | Ten Gods & character | Thinking style, social style, strengths, blind spots |
| 4 | Six dimensions | Career, wealth, marriage, family, children, health |
| 5 | Phase outlook | Opportunity / pressure / volatility type per decade |
| 6 | Event anchors | Year, age, event type, astrological trigger, confidence |
| 7 | Attribution | Why those years, by which mechanism |
| 8 | Forward window | Nodes worth watching in the next 3–5 years, and responses |
| 9 | Summary | Core traits, biggest risk, direction worth taking, critical years |

## Sources and citation boundary

The backbone of the method comes from four verifiable bodies of work:

- Ling Xueyi — *Cai Guan Zi Ping*, *Ge Ju Zhen Zhuan*, *Yong Shen Jing Yi*, *Liu Qin Ao Jue*, *Shen Sha Zhi Yao*, *Shu Zao Feng Ping*
- Yuan Shushan — *Ming Li Tan Yuan*
- Qin Lunshi — *Ba Zi Ying Yong Jing Yan Xue*
- Lu Zhiji — *History of Chinese Fate Studies*, *The Search for Destiny*, *Dynamic Analysis of BaZi*

*Qiong Tong Bao Jian*, *San Ming Tong Hui*, *Di Tian Sui*, *Yuan Hai Zi Ping*, *Zi Ping Zhen Quan*, *Shen Feng Tong Kao*, *Qian Li Ming Gao*, *Xie Ji Bian Fang Shu*, *Guo Lao Xing Zong* are listed as **cross-reference works**: used to check concepts and disagreements, not quoted line by line. If a passage has not been checked against the original, this repo does not write "as the book says". That self-restraint matters more than padding the bibliography.

See [`docs/01-理论源流.md`](docs/01-理论源流.md).

## Disclaimer

This is traditional-culture research and writing-engineering practice. All output is inference inside a symbolic system and **is not a prediction promise, medical advice, investment advice, legal advice, or a basis for life decisions**.

Fate inference cannot know specific events and should never replace personal judgment. For health, marriage, fertility, or career changes, consult the relevant professional.

**Do not use this project to:** judge others (especially without their consent); create fear or induce spending; claim scientific validity; decide major matters for minors.

## License

Docs and prompts: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Commercial use (paid readings, courses, SaaS) requires separate permission.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). The most valuable contribution is not "one more classical text" but **a reusable failure case**: which judgment missed, and whether the error was in the chart, the structure, or the annual trigger.
