# zeeekh35k/agent-browser

⭐ 206 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/zeeekh35k/agent-browser) · [官网](https://zeeekh35k.github.io/agent-browser/) · 个人维护

**为 AI agent 把网页压缩为无障碍树快照的 CLI**

agent-browser 是一个命令行工具：加载网页后将其压缩为紧凑的无障碍树快照，返回带编号的元素引用，供 agent 执行点击或输入操作。不输出原始 DOM 或截图，仅保留结构信息以减少每步 token 消耗。通过 `python -m agent_browser snapshot <url>` 调用，可与任何能运行 CLI 的 agent harness 配合使用，MIT 许可，另在群组中提供 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网页 → 紧凑无障碍树快照，带编号元素引用
- 不输出 DOM 原文与截图，减少每步 token 用量
- 以 CLI 形式提供，任何能调用 CLI 的 agent harness 可用
- MIT 许可

## 适用场景

- 让编码 agent 读取并操作网页内容
- 替代 DOM 抓取，降低 agent 每步 token 消耗
- 接入已有 agent harness 提供网页感知能力

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: agent-browser gives coding agents a cheap way to look at the web: it loads a page, compresses it into a compact acc
> L20: No raw DOM dump, no screenshot tokens — only the structure that matters. Works with any agent harness that can run 

## 星数曲线

```mermaid
xychart-beta
    title "zeeekh35k/agent-browser 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 226
    line [10, 207, 206, 206]
```

2026-12-28 10 → 2027-01-01 206（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d32eb737dd76` · [字段定义](../../DATASET.md)*
