<div align="center">

# Kranth

### Stress-test any idea against thousands of adversarial AI personas before strangers do.

[**Website**](https://kranth.com) &nbsp;·&nbsp; [**Docs**](https://kranth.com/docs) &nbsp;·&nbsp; [**Pricing**](https://kranth.com/pricing) &nbsp;·&nbsp; [**@kranth_ai**](https://x.com/kranth_ai)

</div>

---

Kranth runs adversarial AI persona debates as infrastructure. You POST an idea, the engine spins up hundreds to thousands of personas with distinct biases, archetypes, and worldviews, streams their reactions live, and returns a verdict: a sentiment score, a hostile / neutral / aligned breakdown, the top objections, and the sharpest representative quotes.

It is the room of strangers your idea will eventually meet, available before you ship.

<div align="center">
<img src="https://raw.githubusercontent.com/kranth-ai/.github/main/profile/assets/verdict.png" alt="A Kranth simulation verdict" width="100%" />
</div>

## How it works

1. **Paste an idea.** A launch, a pricing change, a feature, a positioning line, a tweet.
2. **Pick the scale.** 10 to 10,000 personas drawn from 100+ archetypes across 8 voice axes.
3. **Watch the room react live**, then read the verdict. Who is hostile, who is aligned, and the objection you did not see coming.

## Quickstart

```bash
pip install kranth
```

```python
from kranth import Kranth

client = Kranth(api_key="kr_live_…")

sim = client.sims.create(
    idea_text="We're launching a paid Rust devtool. $29/mo, hosted, no self-host.",
    persona_count=1000,
    model_id="claude-sonnet-4-6",
)

for ev in client.sims.stream(sim.sim_id):
    if ev.kind == "sim.complete":
        report = ev.data["report"]
        print("verdict:", report["sentiment_score"])
        for objection in report["top_objections"]:
            print(" ·", objection)
```

## Surfaces

- **REST API** at `api.kranth.com` with live SSE streaming
- **SDKs** in Python, TypeScript, Rust, and Go
- **CLI** via pip, npm, cargo, or Homebrew
- **GitHub App** that runs a Kranth sim on every pull request
- **Dashboard** at [kranth.com](https://kranth.com) for running sims by hand

## See it

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/kranth-ai/.github/main/profile/assets/reactions.png" alt="Live persona reactions" /></td>
<td width="50%"><img src="https://raw.githubusercontent.com/kranth-ai/.github/main/profile/assets/debate.png" alt="Adversarial debate mode" /></td>
</tr>
<tr>
<td colspan="2"><img src="https://raw.githubusercontent.com/kranth-ai/.github/main/profile/assets/personas.png" alt="The persona library" /></td>
</tr>
</table>

## Client libraries

| Language | Repo | Install |
|---|---|---|
| Python | [kranth-python](https://github.com/kranth-ai/kranth-python) | `pip install kranth` |
| TypeScript | [kranth-typescript](https://github.com/kranth-ai/kranth-typescript) | `npm i @kranth/sdk` |
| Rust | [kranth-rust](https://github.com/kranth-ai/kranth-rust) | `cargo add kranth` |
| Go | [kranth-go](https://github.com/kranth-ai/kranth-go) | [setup →](https://github.com/kranth-ai/kranth-go) |
| CLI | [kranth-cli](https://github.com/kranth-ai/kranth-cli) | `npm i -g @kranth/cli` |

---

<div align="center">

**[kranth.com](https://kranth.com)** &nbsp;·&nbsp; Run your first verdict free, no card required.

</div>
