# HMAKT99/AKF

⭐ 26 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/HMAKT99/AKF) · [官网](https://akf.dev) · 个人维护

**给 AI 生成文件打信任戳的文件格式与 CLI 审计工具**

AKF 是一个伴随文件存储信任元数据的格式及配套工具链：对 AI 生成或修改的文件打戳（stamp），记录置信分、验证证据、来源链与合规信息，后续 agent 用 akf check 决定是否需重新验证；戳可携带可重放的 probe recipe，重跑失败判 REFUTED。receipts 子命令读取本机各 coding agent 日志，统计退出码掩盖与假成功。提供 Python/TypeScript 库、CLI、MCP server（11 个工具）、agent skill 及 Claude Code 插件等接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行 ~20 token 的 akf check 告知下个 agent 是否需重新验证
- 可重放 probe recipe：重跑失败判 REFUTED，无 recipe 判 UNREPLAYABLE
- receipts 审计本机 25+ 种 coding agent 日志，识别失败但 exit 0 的记录
- 内嵌多种格式（OOXML/PDF/HTML/PNG/JSON 等），其余用 sidecar

## 适用场景

- 统计我的 coding agent 有多少次测试失败却报成功
- 团队内跨会话、跨工具共享文件验证状态
- 对 AI 参与的产出做 EU AI Act 合规审计

## 场景标签

 · 领域:AI 开发工具/信任与合规

## 证据(README 行号)

> L11:  One <code>akf check</code> line (~20 tokens, ~0.1&nbsp;s) tells the next agent whether to re-verify.
> L47: **Works with the coding agents you already use.** It reads the history each one keeps on your machine: Claude Code,
> L184: AKF ships an MCP server so any AI agent can create, validate, scan, and audit trust metadata.

## 星数曲线

```mermaid
xychart-beta
    title "HMAKT99/AKF 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-26 22 → 2026-12-25 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `63c755b7a89c` · [字段定义](../../DATASET.md)*
