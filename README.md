# Denys Sychov

Senior Software Engineer in Dublin, Ireland, building AI agents and agentic workflows with LLMs, and the backend services they run on, in C#, .NET, Python and MCP.

## Selected work

- [**finance-sentry**](https://github.com/lifekit-hq/finance-sentry): a personal finance platform covering bank accounts, crypto and brokerage, budgets, subscriptions and alerts. ASP.NET Core 9 (modular CQRS), Angular 21 and PostgreSQL; syncs TrueLayer, Monobank, Binance, Revolut X, Interactive Brokers and Inzhur; stored credentials are AES-256-GCM encrypted; versioned releases and an MCP interface for agents.
- [**devclaw**](https://github.com/lifekit-hq/devclaw): an autonomous development loop behind MCP that took a GitHub issue to a merged pull request, gated by a second read-only review session. The README covers the results, what building it taught me, and a [live demo](https://lifekit-hq.github.io/devclaw/).
- [**lifekit-stack**](https://github.com/lifekit-hq/lifekit-stack): the self-hosted platform that runs five AI agents for one operator with Docker Compose. Each agent can call only the tools its config allows; on each pull request that changes that config, a [CI canary](https://github.com/lifekit-hq/lifekit-stack/tree/main/scripts/agent-canary) drives over 100 scripted tool calls and fails if a denied call runs.
- **lifekit-dashboard**: one screen for a personal agent fleet: what is running, what needs me, and how much quota is left. .NET 10 and Angular 21, installable on a phone. Its repository is private for now; the Now page is below, rendered from invented data.
- [**clip**](https://github.com/dsdevq/clip-copy): turns a long video into captioned vertical clips, with a quality gate that measures itself.
- [**career-kit**](https://github.com/lifekit-hq/career-kit): YAML-driven CV tailoring over RenderCV, with one profile of facts and many role variants (Python).
- [**lifekit-common**](https://github.com/lifekit-hq/lifekit-common): the lifekit design system, with shared tokens and Angular components.

<img src="assets/lifekit-dashboard-now.png" alt="The lifekit-dashboard Now page in dark: this week's landed work per project, agent machines, pace and weekly allowance, on invented data." width="640">

The projects live in the [lifekit-hq](https://github.com/lifekit-hq) organization. Since June 2026, coding agents (Claude Code) that I direct have merged over 3,000 pull requests there, most of them into finance-sentry and lifekit-stack: I set the goal and the definition of done, and CI plus a separate review step decide what merges.

## Stack

C#, .NET, ASP.NET Core, EF Core, Python, TypeScript, Node.js, PostgreSQL, Docker, GitHub Actions, Linux, Prometheus, Grafana, Angular, RxJS. AI: Claude, MCP, agents.

## Contact

[LinkedIn](https://www.linkedin.com/in/denys-sychov-4b2819242/) · [LeetCode](https://leetcode.com/dsdevq) · [GitLab](https://gitlab.com/dsdevq)

[![GitHub streak](https://streak-stats.demolab.com/?user=dsdevq)](https://github.com/DenverCoder1/github-readme-streak-stats)
