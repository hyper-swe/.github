<p align="center">
  <a href="https://hyperswe.com"><img src="hero.svg" width="100%" alt="HyperSWE: hold your coding agents to the plan. The loop, drawn on the HyperSWE mark: your plan is approved at gate 1, a round of tests and review runs to gate 2, a round that does not pass goes back to the agent, and a round that passes is merged once you approve it."></a>
</p>

The more code your agents write, the harder it is to know they built what you planned. HyperSWE keeps every change tied to your plan, from the first task to the merge. It works with Claude Code and Codex, and it doesn't write code.

```sh
curl -fsSL https://github.com/hyper-swe/releases/releases/latest/download/install.sh | sh
```

Free beta, with no account. It runs on macOS 14 or later on Apple silicon, and on Linux on x86-64.

| Tool | What it does |
|---|---|
| [**mtix**](https://github.com/hyper-swe/mtix) | Holds your plan as a tree of tasks. Each agent claims one and gets its context. |
| [**mgit**](https://github.com/hyper-swe/mgit) | Records the work as small commits tagged with the task, and runs builds and tests in a sandbox you set up. |
| [**hyperswe**](https://github.com/hyper-swe/releases) | Runs your tests itself and records an independent code review before you approve the merge. |

One installer provides all three, in versions tested together.

**Start here:** [how it works](https://hyperswe.com/how-it-works/), [get started](https://hyperswe.com/get-started/), or the [guide](https://github.com/hyper-swe/releases#readme) to every command.

**Follow:** [X](https://x.com/hyperswe_ai), [LinkedIn](https://www.linkedin.com/company/hyperswe), [YouTube](https://www.youtube.com/@hyperswe), or the [release feed](https://github.com/hyper-swe/releases/releases.atom).
