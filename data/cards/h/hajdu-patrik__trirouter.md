# hajdu-patrik/trirouter

⭐ 128 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/hajdu-patrik/trirouter) · [官网](https://trirouter.vercel.app) · 个人维护

**为 Claude Code/Codex/Antigravity 提供提示词路由与代理编排的 Python 工具**

trirouter 以 hook/MCP 方式嵌入 Claude Code、OpenAI Codex 与 Google Antigravity 三个工具，在每条提示词发送前决定所用模型与推理档位、并行代理数量（严格令牌预算）、匹配的共享技能（~/.skills）、是否需确认不可逆操作及回答语言；保护进行中的工作不被后续提示打断。路由决策来自 JEV（TypeSafe）云服务，无 key 时回退到内置本地分类器。因 hook 无法切换运行中模型，工具为每个（模型，档位）组合生成 worker 代理并由路由器分派。仅依赖 Python 标准库，需 Python 3.10+。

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

- 在三个工具（CLI/桌面/远程）中统一拦截并路由每条提示词
- JEV 云路由或内置本地分类器双后端，开箱即用
- 为每个（模型，档位）生成 worker 代理以强制执行模型选择
- SkillSpector 扫描第三方技能并支持隔离区管理

## 适用场景

- 在 Claude Code、Codex、Antigravity 间统一管理模型选择与成本
- 限制每条提示词的并行代理数量以控制令牌预算
- 在多个工具间共享同一技能文件夹
- 通过手机远程控制本机的编码会话

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **trirouter** runs before every prompt you send to Claude Code, OpenAI Codex or Google Antigravity –
> L78: **Model and effort are enforced, not suggested.** No tool lets a hook switch the running model, so trirouter
> L96: **Skills.** `~/.skills` is the one skill folder: Claude Code and Codex see it through per-skill links, Antigravity

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/trirouter 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 84 --> 129
    line [88, 87, 89, 91, 93, 95, 97, 98, 102, 104, 106, 111, 109, 111, 112, 113, 117, 119, 122, 123, 124, 125, 126, 126]
```

2026-11-25 88 → 2026-12-24 126（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4f360a549207` · [字段定义](../../DATASET.md)*
