# Mrbaeksang/deepcloak

⭐ 63 · Python · MIT · 推送 2026-11-06 · [GitHub](https://github.com/Mrbaeksang/deepcloak) · [官网](https://deepcloak.vercel.app) · 个人维护

**研究者使用的本地优先研究工具：显式记录抓取决策并输出带引证报告**

基于 local-deep-research 与 CloakBrowser 的 CLI 与 MCP 封装：普通抓取遇到 Bot Wall（如 Cloudflare/DataDome 挑战）时升级为浏览器隐形抓取，并对每个 URL 记录 Evidence Record（含失败与跳过），最终生成带引证的 report.md 与 evidence.json。默认遵守 robots.txt、本地运行、无需 API key 即可起步；LLM 可选云端 API 或本地 ollama/lmstudio/llamacpp。要求 Python 3.12+，setup 需下载隐形浏览器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bot Wall 检测后升级 Stealth Fetch，并做 Bypass 复检
- 每个 URL 生成 Evidence Record，报告附引证与 evidence.json
- CLI、MCP server、Claude skill 三种使用方式
- 支持 ollama/lmstudio/llamacpp 等本地 LLM 提供方

## 适用场景

- 撰写需要来源引证的调研报告
- 研究被 Cloudflare 等挑战页挡住的网页资料
- 让 agent 通过 MCP 调用 deep_research 读取受墙来源
- 无 API key 的本地化研究流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: A CLI and MCP wrapper around local-deep-research and CloakBrowser. It retries selected failed fetches in a browser a
> L32: It's a thin, local-first orchestrator over two great projects: `local-deep-research` (the research loop) and `Cloak
> L76: DeepCloak runs as a stdio **MCP server** exposing `deep_research(query, depth, provider, model)`, `quick_summary(qu

## 星数曲线

```mermaid
xychart-beta
    title "Mrbaeksang/deepcloak 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-30", "2026-12-31"]
    y-axis "stars" 60 --> 64
    line [61, 62, 63, 63]
```

2026-12-02 61 → 2026-12-31 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2bb91a1fa7b5` · [字段定义](../../DATASET.md)*
