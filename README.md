# Skills by Esther Design

Agent skills for designers who ship with agents.

I'm a design technologist building the design step of an agentic software factory, where a spec goes in and working UI comes out. These skills are what I write when the agent keeps making the same mistake. They're shared in the open, unfinished, and they change as I learn.

I write about the work behind them at **[Esther Design on Substack](https://estherdesign.substack.com)**.

## Skills

| Skill | What it does |
|---|---|
| [`design-first-cut`](skills/design-first-cut/SKILL.md) | Turns a spec, wireframe and design system into a first-cut UI without the usual agent habits: building from the parts list, reading requirements too literally, patching until the screen is overworked, and forgetting your corrections. |

### design-first-cut

I built an agent workflow for the design step of our software factory, and a vibe-coded HTML wireframe still beat it on almost every design principle. This skill is my response. In short:

1. **Read for the job, not the order.** "Bill needs to see XYZ" becomes "Bill is trying to confirm nothing is broken before his 9am executive risk meeting."
2. **Decide where the complexity goes** (Tesler's Law). Rank the decisions on the screen, and let the system absorb what it can.
3. **Compose first, then go to the pantry.** The design system is a pantry, not a menu. If nothing fits, propose a new pattern and flag it for the team.
4. **Make every element earn its place.** No requirement-as-copy, no decorative charts, not everything loud.
5. **Beat the wireframe.** If the grey boxes are better, use their structure.

It also redesigns instead of patching, and writes your corrections down so you don't have to say them twice.

**[Read the post that started it →](https://estherdesign.substack.com/p/the-wireframe-still-beats-the-agent)**

## Install

**Claude Code (plugin)**

```
/plugin marketplace add acuraintegurl/skills
/plugin install esther-design@esther-design
```

**Claude Code (just the skill)**: copy `skills/design-first-cut/` into `~/.claude/skills/`, or into `.claude/skills/` inside your project.

**Claude.ai**: zip the `design-first-cut` folder and upload it where you manage your skills.

## Tell me what breaks

These come from real runs on a real product, and they're far from done. If a skill helps, or makes things worse, open an issue or reply to [the newsletter](https://estherdesign.substack.com). I'd love to know what's working for you.

## License

MIT
