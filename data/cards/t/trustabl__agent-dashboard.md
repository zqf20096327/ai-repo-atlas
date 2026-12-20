# trustabl/agent-dashboard

⭐ 68 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/trustabl/agent-dashboard) · [官网](https://www.trustabl.ai) · 组织维护

**本地单用户 Web 仪表盘：对 agent 仓库运行可靠性扫描与网络探测**

以 Next.js 构建的本地 Web UI，仅绑定 127.0.0.1 运行，封装 trustabl 的 Analyzer、Forge、Probe 三个 CLI：对用户自有仓库执行 agent 可靠性扫描、技能生成与网络访问探测，输出按严重程度分类的 findings 及 SARIF、SKILL.md、probe.json 等工件。每次运行从 GitHub releases 下载最新 CLI 并校验 SHA-256，可用 tools.lock.json 固定版本。状态存于 ~/.agent-dashboard（SQLite）；Probe 需 Docker（或 OpenShell）及 OpenAI 兼容 LLM 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 Analyzer/Forge/Probe 三个 CLI，无需单独安装
- 仅绑定 127.0.0.1 本地运行，无登录与用户模型
- 每次运行下载最新 CLI 并做 SHA-256 校验，支持版本锁定
- 运行产物含 SARIF、SKILL.md、网络策略草稿等工件

## 适用场景

- 对自己开发的 agent 仓库定期跑可靠性扫描
- 在合并前探测 agent 的网络访问行为
- 通过 Generate skill 为本地 agent 文件夹生成 SKILL.md

## 场景标签

 · 领域:开发者工具/agent 可靠性

## 证据(README 行号)

> L16: Agent dashboard runs reliability scans, skills and network access probes on your
> L26: |Forge|agent-reliability-analyzer|`trustabl forge`, `trustabl forge check`|

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-dashboard 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-12-06", "2026-12-19", "2026-12-20"]
    y-axis "stars" 61 --> 69
    line [62, 67, 66, 67, 68, 68]
```

2026-11-21 62 → 2026-12-20 68（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `80f50d6854c0` · [字段定义](../../DATASET.md)*
