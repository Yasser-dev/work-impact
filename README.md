# Work Impact

Work Impact is an agent-agnostic skill that turns rough notes into impact logs, performance reviews, constructive feedback, and résumé bullets. It chooses a writing framework, asks about missing evidence, and keeps individual contributions distinct from team results.

> I added a sample request to the setup guide. Two new hires used it to finish setup without help. I don’t know how much time they saved. Write a résumé bullet.

**Example output**

- Wrote a sample request that helped two new hires complete setup independently.

## Install with npx

With Node.js and npm installed, run this command from the project where you want to use Work Impact.

```sh
npx skills add Yasser-dev/work-impact
```

Add `--global` to make it available across projects. The [Skills CLI](https://github.com/vercel-labs/skills) handles installation. The skill itself uses only Markdown.

To install from a local checkout, run this command from the repository root.

```sh
npx skills add .
```

## Shortcuts

In [Claude Code](https://code.claude.com/docs/en/skills), type `/work-impact` followed by an action and your notes.

```text
/work-impact help
/work-impact log Added a setup example. Two new hires used it without help.
/work-impact resume Turn that entry into one bullet for a developer education role.
/work-impact feedback Tuesday’s report omitted browser versions. I reran three tests.
```

In [Codex CLI or IDE](https://developers.openai.com/codex/skills/), use `$work-impact log …` or select Work Impact from `/skills`. In other tools, invoke the skill as usual and give it the same action and notes. The actions are part of one skill, so they do not appear as separate slash commands.

| Action | What it does |
| --- | --- |
| `help` | List actions and show two examples. |
| `discover` | Ask one question at a time to uncover impact. |
| `log` | Draft an impact log entry. |
| `summary` | Summarize contributions for a period. |
| `feedback` | Draft constructive feedback with a next step. |
| `praise` | Recognize a specific contribution. |
| `review` | Draft a self-appraisal, peer review, or manager review. |
| `resume` | Write résumé bullets for the target role. |
| `interview` | Turn an experience into an interview story. |
| `update` | Write a leadership brief or decision request. |
| `goal` | Draft a measurable development goal. |
| `coach` | Explore a choice one question at a time. |
| `retro` | Reflect on an event and propose a next step. |

You can still write a normal request. To save a log entry, explicitly ask for a file update.

## Other ways to use Work Impact

Work Impact follows the [Agent Skills specification](https://agentskills.io/specification). All instructions and guides are Markdown. Ordinary drafting needs no scripts, plugins, or network access.

- **Agents with skill support** — Download or clone this repository. Copy the entire [work-impact](work-impact) folder into your agent’s skills directory. Keep `SKILL.md` and `references/` together.
- **Agents with file access** — Ask the agent to follow [work-impact/SKILL.md](work-impact/SKILL.md) and read the relevant guides.
- **Chat tools** — Attach or paste the [single-file edition](dist/work-impact.md) with your request.

## Try it

- “Interview me about the impact of migrating our app to Expo. Ask one question at a time.”
- “Help me ask a teammate to include browser versions in test reports. I had to rerun three cases after Tuesday’s report left them out.”
- “Use my Q2 impact log to draft a self-appraisal against these criteria. Flag any gaps in the evidence.”
- “Turn the same notes into a leadership update and a public résumé bullet. Keep client names and internal figures private.”

## How it chooses a framework

| Writing task | Framework |
| --- | --- |
| Impact logs and résumé bullets | CAR or XYZ |
| Appraisals, promotion cases, and interview stories | STAR or STAR-L |
| Constructive feedback and recognition | COIN or SBI |
| Leadership updates and decision requests | BLUF |
| Development goals and coaching | SMART or GROW |
| Retrospectives | What? So what? Now what? |

You can also request a framework by name. The [writing guide](work-impact/references/writing/asd-ste100.md) adapts ASD-STE100 for workplace English. It does not certify compliance.

## Keep a private impact log

Ask for a draft to keep an entry in chat. To reuse entries across sessions, ask the agent to save a Markdown log in a private location outside this repository. If the agent cannot write files, it returns text you can save yourself.

The [record-keeping guide](work-impact/references/records.md) explains how updates and corrections work. The [evaluation scenarios](work-impact/evals/scenarios.md) use fictional examples to test the skill.

## License

[MIT](LICENSE) © 2026 Yasser (Yasser-dev).
