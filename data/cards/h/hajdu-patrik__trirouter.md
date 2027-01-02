# hajdu-patrik/trirouter

⭐ 147 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/hajdu-patrik/trirouter) · [官网](https://trirouter.vercel.app) · 个人维护

**为 Claude Code/Codex 等编码代理做提示路由的 CLI 工具**

trirouter 是安装在本地的 Python 路由层：在每个发送给 Claude Code、OpenAI Codex、Google Antigravity 或 Kimi Code 的提示前运行，决定该请求使用哪个模型与推理档位、可并行的子代理数量（有 token 预算上限）、匹配的技能、请求是否不可逆、以及回答语言。决策由 JEV（TypeSafe/OpenRouter key）驱动，无 key 时用内置本地分类器兜底。通过 hooks 与 MCP 服务器接入各工具，模型与档位通过为每对（模型，档位）生成的 worker 代理来强制执行，而非建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单请求级路由：模型、推理档位、并行代理数、技能与语言决策
- hooks + MCP 双接入面，覆盖 CLI、桌面应用、Remote 与 web 会话
- ~/.skills 共享技能文件夹，SkillSpector 扫描与隔离区机制
- 无 JEV key 时内置本地分类器，开箱即用

## 适用场景

- 让多个编码代理 CLI 共享一套路由与档位策略
- 控制 Claude Code 会话的模型成本（主模型降档、难任务升级 worker）
- 跨 Claude Code/Codex/Kimi Code 统一管理与扫描第三方技能

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **trirouter** runs before every prompt you send to Claude Code, OpenAI Codex, Google Antigravity or Kimi Code –
> L67: prompt ─► hook / MCP tool ─► trirouter/core.route()
> L83: **Model and effort are enforced, not suggested.** No tool lets a hook switch the running model, so trirouter

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/trirouter 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 92 --> 152
    line [97, 98, 102, 104, 106, 111, 109, 111, 112, 113, 117, 119, 122, 123, 124, 125, 126, 128, 130, 131, 132, 139, 143, 147, 147]
```

2026-12-04 97 → 2027-01-02 147（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `99d5e82f8313` · [字段定义](../../DATASET.md)*
