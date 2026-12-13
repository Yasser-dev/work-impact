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
