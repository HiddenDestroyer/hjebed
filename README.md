> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# EdgeLab Trading Skills

**A research and trade-review toolkit for AI agents.**

**So that every trading decision has evidence, a record, and can be reviewed.**

> **by 杰尼马 (EdgeLab)** · WeChat Official Account: 杰尼马 · X [@jienima8635](https://x.com/jienima8635)

中文（下方） ｜ [**English**](#english)

[![license](https://img.shields.io/badge/license-CC%20BY--NC%204.0-informational)](LICENSE)

It turns research, decision framing, trade records, and outcome review into one workflow you can keep coming back to. The 11 Agent Skills cover stock and options research, concept breakdown, strategy math, and evidence review of public posters, and they help you save progress, pick up the last research session, and put together review reports.

When research is scattered across chats, notes, and spreadsheets, the next session usually remembers the conclusion and forgets the reasoning. These Skills are built to keep the reasoning itself: **facts and sources, AI inference, your own judgment, and later outcomes are each recorded separately**. The original judgment stays as it was; revisions carry their own evidence, so a review can be checked against what was actually known at the time.

The project installs into an existing Agent as `SKILL.md` instructions, scripts, and a shared record convention. Install paths are provided for Claude Code, Codex, CodeBuddy, and WorkBuddy; what actually works depends on the host, its tools, data permissions, and installed dependencies. You make the trading decisions yourself; broker connections are read-only.

> These skills are **open source and free for non-commercial use**. The "proprietary data" mode of `elab-research` (radar / panic index) needs an EdgeLab member token to read. Without a token you can try the public-data route; whether data comes back depends on the tools you have installed and on data source availability.

The current version is defined by [`_shared/SUITE_VERSION`](_shared/SUITE_VERSION); what changed in each release is in the [CHANGELOG](CHANGELOG.md), and versions you can roll back to are listed under [Tags](https://github.com/makinotes/elab-trading-skills/tags).

**Release status**: This update is a pre-release. The difference between stable and pre-release builds is explained in [Releases](https://github.com/makinotes/elab-trading-skills/releases); actual host behavior and optional interfaces still need to be confirmed in your own environment.

**Language coverage**: This page is available in Chinese and English; most `SKILL.md` execution instructions and each Skill's README are still primarily in Chinese. English prompts can be tried, but the English workflows have not yet gone through systematic behavior acceptance.

## What can a single research session leave behind?

| Stage | What it helps you do | What it leaves behind |
|---|---|---|
| Research | Check sources and concepts, compute risk and return, look for counter-evidence | Sources, assumptions, data gaps, and questions still to verify |
| Decision framing | Separate evidence, rules, risk, and emotion; test the conditions behind a call | Your own judgment and the conditions that would prove it wrong |
| Trade records | Open a case before the fact, update it as new information arrives, backfill what actually happened | Records stamped with time and rule version, with the reasoning behind each revision kept |
| Review and continuation | Lay out outcomes against the original plan, restore an archive and keep researching | How the judgment changed, where execution drifted, and what to check next time |

These stages are called as needed. Each Skill works on its own; a shared record format and source labels let them hand off to one another. Only by recording the pre-trade judgment first and backfilling outcomes later can you examine how rules, execution, and results relate to each other.

## First try (no membership token needed)

Once installed as described in [安装说明](#安装), type `$elab-deconstruct` in Codex or `/elab-deconstruct` in Claude Code, then ask:

> Is delta-neutral the same as risk-free? Use a made-up example to explain the difference between net delta, gamma, and vega, without looking up live quotes.

This example only needs concept breakdown; no broker account or EdgeLab member data required. Check whether the answer explains that a net delta near zero still leaves other risks, and whether it labels the example as made up.

Then call `elab-save` to store what you understood and what's still unresolved, switch to another session, and call `elab-restore` to get that archive back. That gives you a first pass through "break it down → record it → pick it up again" before setting up other data sources as needed.

## What does each Skill do?

Click a name to see its purpose, inputs, outputs, and limits. If you're not sure which to pick, start with **elab 主入口**.

| Skill | What it does | When to use it |
|---|---|---|
| [elab](elab/README.md) | Picks the right Skill for your question, and walks you through connecting to or choosing a broker data source | You don't know which tool to use, or you want to specify Futu, Longbridge, or IBKR data |
| [elab-research](elab-research/README.md) | Researches stocks, ETFs, options, or sectors, bringing together data, risks, and counter-evidence | You want the fundamentals, options environment, sector crowding, or current conditions for a name |
| [elab-diagnosis](elab-diagnosis/README.md) | Lays out the evidence, risk, rules, and emotion behind a trading decision, and reviews the whole approach | You're stuck on "should I buy, sell, or add?", and need to think the question through |
| [elab-trade](elab-trade/README.md) | Records trading decisions, reads positions and fills, reviews statements, and organizes trading rules | You want to open a case, update a judgment, backfill an outcome, or review your own trades |
| [elab-model](elab-model/README.md) | Uses local scripts to compute expected return, Kelly sizing, and the risk/return of options structures | You already have win rates, P&L, or contract parameters and want to get the math straight |
| [elab-deconstruct](elab-deconstruct/README.md) | Explains the definition, practical meaning, common mix-ups, and failure conditions of options and investing concepts | You want to understand IV, delta neutrality, or hedging, or pin down a vague term |
| [elab-benchmark](elab-benchmark/README.md) | Examines a trader's or strategy's evidence, method, and the conditions that make it reproducible | You want to judge whether an approach is worth learning, and which parts can be borrowed |
| [elab-futu-research](elab-futu-research/README.md) | Archives public content from Futu or Tiger Brokers posters, reviewing their views and claimed trades against point-in-time evidence | You want to
GitHub 仓库现名为 `makinotes/elab-trading-skills`。`elab-*` Skill 名称、内部目录、相对链接、安装位置和本地记录路径保持不变；已有安装无需因仓库改名而重装。

旧仓库地址由 GitHub 重定向，新安装示例显式使用本地目录 `elab-skills`，因此后续 `cd elab-skills` 与原来一致。已有 checkout 可继续使用，也可在其目录中更新远端地址：

```bash
git remote set-url origin https://github.com/makinotes/elab-trading-skills.git
```

无需重命名本地文件夹，软链安装和已配置的更新任务可保留原路径。历史 Releases、Tags 和 Issues 随仓库保留；维护者不要重新占用旧仓库名，以免中断重定向。见 [GitHub 仓库改名说明](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository)。

### 一键装（推荐）

需要 Git、Bash 和 Python 3.9+（标准库，无需额外安装包）。

```bash
git clone https://github.com/makinotes/elab-trading-skills.git elab-skills
cd elab-skills
bash install.sh
```

脚本按本机目录识别安装目标，把 11 个 `elab*` skill 和 `_shared` 装进对应 skills 目录。`elab-futu-research` 已内置，不再需要单独安装另一个仓库。支持以下四种安装路径；这张表说明安装位置，不代表四个宿主均已完成行为实测：

安装和更新用本机 `.elab-install.json` 清单管理套件文件，先检查所有目标再暂存与替换；失败会回滚。复制模式保留未管理文件和第三方扩展，软链模式遇混合目录会停止。`_shared` 必须单独验证归属；源码与替换目标相交时拒绝安装。清单内的本地修改仍会被替换，请先备份。

没有清单的旧安装只自动接管与当前源一致、或匹配本地 `vX.Y.Z` tag 同路径内容的文件。未知的同路径文件会使迁移停止，原目录保持不变；请先备份并处理冲突，不要直接删除共享目录来绕过检查。

| Agent | 个人 skills 目录 |
|---|---|
| Claude Code | `~/.claude/skills/` |
| OpenAI Codex | `~/.codex/skills/` |
| CodeBuddy | `~/.codebuddy/skills/` |
| WorkBuddy | `~/.workbuddy/skills/` |

其他用法：

```bash
bash install.sh --list          # 只看识别到哪些 agent，不动文件
bash install.sh --link          # 软链模式：以后 git pull 就自动更新，不用重装
bash install.sh claude codex    # 只装指定的
```

### 手动装

不想跑脚本，或者用的 agent 不在上面这张表里：确认目标目录没有需要保留的同名文件后，把 `elab*` 和 `_shared` 拷进它的 skills 目录。

```bash
mkdir -p ~/你的agent/skills/
cp -R elab-skills/elab* elab-skills/_shared ~/你的agent/skills/   # _shared 是通用规范，别漏
```

能读文件和运行命令的 Agent 可尝试读取 `elab/SKILL.md`，再按需读取各 `elab-<名>/SKILL.md` 手动执行。数据获取和计算仍需相应的运行环境、工具及权限；没有原生 Skill 机制时，不保证自动发现、路由或完整能力可用。

### 怎么触发

按 runtime 不同：Claude Code 用斜杠命令 `/elab` 或直接说人话；Codex 用 `$elab` mention、`/skills`，或自然语言隐式匹配；CodeBuddy / WorkBuddy 按其调用习惯。skill 内文写的 `/elab-xxx` 泛指「调用对应 skill」。

默认私人状态保存在 `~/.elab/`。也可以直接说：“这次状态都存到当前项目的 `./state`，项目名用 `research-demo`；保存后给我接续路径。”同一次工作中的研究、存档、交易和报告会沿用指定状态根与项目；换新会话时把保存回执里的路径一起带上。自定义状态根不搬移会员 token 或券商凭证，也不修改宿主配置。目录与来源交接规则见 [`_shared/schema.md`](_shared/schema.md)。

拿不准用哪个：Codex 输入 `$elab`，Claude Code 输入 `/elab`；主入口会把你路由到对应 skill。

你也可以直接说：“我要用富途数据”“以后默认用长桥”“用 IBKR 查看我的历史成交”。`elab` 会先检查连接并给出当前 runtime 的安装/授权方法；验证通过后，公开市场、资讯和期权数据交给 `elab-research`，账户、持仓、订单与成交交给 `elab-trade`。连接器说明见 [`_shared/broker-connectors.md`](_shared/broker-connectors.md)。

## 更新

skill 会持续迭代。**一键更新（推荐）**——在 elab-skills 目录里跑：

```bash
bash update.sh
bash update.sh --to vX.Y.Z   # 将 vX.Y.Z 换成 Tags 中实际存在的版本；不改变当前 Git 工作树
```

它要求干净的 Git 工作树，先获取上游版本并显示变更，完成预检和暂存后再更新源码与已安装套件。四个 runtime 都会检测，但只更新已有本套件安装的目标；复制和软链模式均按安装清单处理。显式 `--to` 回退会改成固定版本的复制安装。

默认更新会先备份受影响的源码顶层目录（包含其中的 ignored 文件，需要相应磁盘空间）。Git 检出失败时直接恢复原文件与安装，并把失败现场保留在仓库旁的 `.elab-checkout-backup-*` 目录，控制台会给出路径；确认不需要其中的改动后再手动清理。

**自动更新（可选，一次性设置）**——跑一次，之后每天自动跟进最新版：

```bash
bash install-autoupdate.sh        # 默认每天 9:00；bash install-autoupdate.sh 21 改 21:00
```

> 手动等价：`git pull` 后，cp 装的重跑一次 `bash install.sh`，软链装的即自动生效。
> 每次改动都记在 `CHANGELOG.md`（版本 + 一句话），pull 完扫一眼就知道变了什么。
> 正式版本使用 `vX.Y.Z` Git tag；`--to` 只接受已发布 tag，方便错误版本快速回退。
> ⚠️ 自动更新 = 主理人 push 后静默跟进；想先看变更再更就别开，用手动。

> ⚠️ **本地改过 skill 文件的注意**：清单内的套件文件会被新版本替换，先备份；未管理文件在复制模式保留。软链安装的源码有本地改动时，`update.sh` 会停止。想自定义，三选一：
> ① 改进建议**提 PR**（见 `CONTRIBUTING.md`），合并后所有人受益；
> ② **fork / 复制一份出去改**，代价是脱离更新通道，之后自己手动合并上游；
> ③ **个人偏好写进你 agent 的全局配置**（Claude Code 的 `CLAUDE.md` / Codex 的 `AGENTS.md` / CodeBuddy 与 WorkBuddy 的对应全局规则文件）去覆盖行为，不动 skill 文件本身——这样既保留偏好又不挡更新（推荐）。

## 公开博主研究说明

`elab-futu-research` 使用 Python 3.9+ 标准库，无需 API key，不登录账户，也不读取浏览器 Cookie。运行前必须明确选择时间范围；公开接口、限流和平台可见性决定归档边界。虚构样例见 [报告](docs/elab-futu-research/sample-report.md) 与 [概览卡](docs/elab-futu-research/sample-card.png)。

## 券商数据接入（可选）

v0.4.0 支持引导连接富途官方 Agent Skills + OpenD、长桥官方 CLI/MCP、IBKR 官方 MCP。默认只读，可用于资讯、行情、期权、账户、持仓、订单和成交；不会因为一句“我要用某家数据”就自动安装软件、扩大 OAuth 权限或执行交易。

连接偏好只保存 provider 名称到 `~/.elab/broker-connectors.json`，不保存账户、密码、Token 或 App Secret。每次真实取数仍现场验证连接、权限、时间戳和实时/延迟状态。

## EdgeLab 会员数据（可选）

`elab-research` 的自研模式可接入 EdgeLab 雷达 / 恐慌指数数据。接入方式：把会员 token 存到 `~/.elab/token`，并设为仅本人可读写（`chmod 600 ~/.elab/token`）；客户端在进程内读取，勿把 token 发到对话。客户端拒绝重定向，错误只输出状态码和脱敏说明。没有 token 时仍可使用不依赖会员数据的功能。

## 合规

这些 skill 用于**投资者教育与方法论**，不构成投资建议、不荐股、不喊单、不承诺收益。所有决策由使用者自行作出。

本仓库是公开产品仓，只接收安装所需的 skill、脚本、文档、虚构样例与普通单测。个人对话、账户数据、真实持仓、飞书暂存及内部评测资产不得进入本仓库；提交前运行 `python3 scripts/privacy_gate.py`。该检查可在本地独立执行，GitHub CI 提供同一检查的可选自动化。

## 作者

**杰尼马**（EdgeLab）。专注美港股与期权研究，持续记录方法、工具与实盘。

- 微信：**flywithmk**（添加时注明 `Skills`）
- 飞书：[点击添加联系人](https://www.feishu.cn/invitation/page/add_contact/?token=5d4qe0e8-1811-42d5-80e3-89f8bf4017b7&unique_id=6cJdoAGOM3fGDI98z5Gdug==)
- 公众号：**杰尼马**
- X：[@jienima8635](https://x.com/jienima8635)
- GitHub：[makinotes](https://github.com/makinotes)

交流工具用法、反馈数据勘误或研究方法，可用上面的联系方式，也可以扫码：

| 微信 | 飞书 |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/f5f01d2f-698e-41fa-9537-4d5f1e49f737" alt="微信：flywithmk" width="200"> | <img src="https://github.com/user-attachments/assets/dcdbe051-ad4d-4ab4-9224-a040159de30a" alt="飞书：点击上方链接添加" width="200"> |

用得上就点个 star，有问题开 issue。

---

## English

**EdgeLab Trading Skills — research, decision review, and trade journaling for your AI agent.**

Give each trading decision a rationale, a record, and a review. These 11 skills help connect equity and options research, decision review, trade records, and follow-up. Save what you learned, resume it in a later session, and compare outcomes with what you recorded at the time.

**Facts and sources, AI inferences, your own judgments, and later outcomes stay distinct.** Original judgments are preserved, with reasons recorded for subsequent changes. This makes it easier to examine how evidence, rules, and execution shaped a decision.

The skills run inside your existing agent using `SKILL.md` instructions, scripts, and shared record formats. Available behavior depends on the host, installed tools, dependencies, and data permissions. You make the trading decisions; broker connections are read-only.

**Release status:** This update is a prerelease. See [Releases](https://github.com/makinotes/elab-trading-skills/releases) for stable and preview versions; host behavior and optional integrations still need confirmation in your environment.

The source is public and noncommercial use is free. One optional mode in `elab-research` reads EdgeLab's own data (a fear index and crowding radar) and needs a member token. Without a token, public data paths may be available depending on installed tools and source availability.

The current version is in [`_shared/SUITE_VERSION`](_shared/SUITE_VERSION); see [CHANGELOG](CHANGELOG.md) for changes and [Tags](https://github.com/makinotes/elab-trading-skills/tags) for versions you can roll back to.

**Language status:** This page has an English overview. Most `SKILL.md` instructions and individual skill guides are still written in Chinese. You can try English prompts, but the English workflows have not completed comprehensive behavioral validation.

### What the workflow leaves you with

| Stage | What you keep |
|---|---|
| Research | Sources, assumptions, counterevidence, and unanswered questions |
| Decision review | Your judgment and the conditions that would invalidate it |
| Trade records | Dated records, rule versions, reasons for changes, and actual outcomes |
| Review and resume | Changes in reasoning, deviations from the plan, and questions to revisit |

Use each skill independently or connect them through the shared record formats and source labels. Steps are invoked as needed.

### The 11 skills

| Skill | What it does |
|---|---|
| [`elab`](elab/README.md) | Entry point — routes your question to the right skill, guides broker connection |
| [`elab-research`](elab-research/README.md) | Research a stock, ETF, option or sector; picks a method per question, ends with forced self-refutation |
| [`elab-diagnosis`](elab-diagnosis/README.md) | Work through a trading decision — rationale, risk, rules, emotion; or audit your whole approach |
| [`elab-trade`](elab-trade/README.md) | Log decisions before entry, update positions, diagnose broker statements, distil a playbook |
| [`elab-model`](elab-model/README.md) | Local scripts for expected value, Kelly fraction and options structure math |
| [`elab-deconstruct`](elab-deconstruct/README.md) | Break options concepts (IV, delta-neutral, hedging) down to operational atoms |
| [`elab-benchmark`](elab-benchmark/README.md) | Check whether a trader's claimed results and method are real and reproducible |
| [`elab-futu-research`](elab-futu-research/README.md) | Archive public Futu/Tiger blogger pages and audit claims against point-in-time prices |
| [`elab-save`](elab-save/README.md) · [`elab-restore`](elab-restore/README.md) · [`elab-report`](elab-report/README.md) | Save research state, resume it in a new session, merge snapshots into a review report |

### Install

Requires Git, Bash and Python 3.9+; no additional Python packages are needed.

```bash
git clone https://github.com/makinotes/elab-trading-skills.git elab-skills
cd elab-skills
bash install.sh          # detects your runtime and installs
bash install.sh --list   # show detected runtimes only, change nothing
bash install.sh --link   # symlink mode: `git pull` is all you need to update
```

Installs into `~/.claude/skills/`, `~/.codex/skills/`, `~/.codebuddy/skills/` or `~/.workbuddy/skills/`. Installation uses an ownership manifest, preflights all targets and stages replacements with rollback. Copy mode preserves unmanaged files and third-party extensions; link mode refuses mixed directories. `_shared` must establish its own ownership. Updates require a clean checkout and touch only existing suite installations. Back up edits to managed files first. For any other agent, copy `elab*` and `_shared` into its skills directory — `_shared` is required. Supporting an install path is not a claim that every host behaves identically; available data and tools depend on the host, installed dependencies and your own authorisation.

Legacy files without a manifest must match the current source or a local release tag before adoption; unknown conflicts stop migration without replacing the old installation. Default updates back up affected checkout directories, including ignored files. Failed Git updates restore the old checkout and retain recovery copies beside the repository; the error message gives their location.

The repository is now `makinotes/elab-trading-skills`. Existing `elab-*` skill names, relative links, installation paths, and local records are unchanged. GitHub redirects the previous repository URL; existing installations need no reinstall for the rename. The clone command above explicitly keeps the local folder name `elab-skills`. In an existing checkout, you may update its remote with `git remote set-url origin https://github.com/makinotes/elab-trading-skills.git`; keep its local path to preserve symlinks and scheduled updates.

Trigger with `/elab` (Claude Code), `$elab` (Codex), or just describe what you need.

For a first try without a broker account or member token, invoke `/elab-deconstruct` in Claude Code or `$elab-deconstruct` in Codex, then ask: “Does delta-neutral mean risk-free? Use a hypothetical example to explain net delta, gamma and vega. Do not look up live market data.” Check that the answer names risks beyond net delta and labels the example as hypothetical.

Then use `elab-save` to record what you learned and what remains unresolved. In a new session, use `elab-restore` to resume from that saved record.

### Boundaries

These skills are for **investor education and method** — no recommendations, no signals, no stock picks, no promised returns. Every decision is yours. Broker connectors (Futu, Longbridge, IBKR) are read-only and never installed or authorised without your explicit action. `elab-futu-research` works only on public pages: it does not log in, read cookies, or collect private messages.

Licensed **CC BY-NC 4.0** — noncommercial use, sharing and adaptation are permitted with attribution. The restriction covers uses primarily intended for commercial advantage or monetary compensation; it is broader than resale. This project is *source-available*, not OSI-approved open source. See the [license](LICENSE) and [Creative Commons summary](https://creativecommons.org/licenses/by-nc/4.0/).

Questions or corrections: open an issue, or reach me on WeChat **flywithmk** / X [@jienima8635](https://x.com/jienima8635).

## License

**CC BY-NC 4.0**（署名-非商业性使用）——源码公开，允许在遵守署名等许可条件下进行非商业使用、修改和分享。限制包括但不限于转卖或打包进付费产品；具体范围以 [LICENSE](LICENSE) 和 [Creative Commons 许可说明](https://creativecommons.org/licenses/by-nc/4.0/)为准。

> 说明：非商业条款使 CC BY-NC **不属于 OSI 定义的「开源许可证」**。对外请称这套 skill「源码公开、非商业使用免费」，不要把限制简化为「仅禁止商业转售」。


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
