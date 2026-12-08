# hajdu-patrik/trirouter

⭐ 106 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/hajdu-patrik/trirouter) · [官网](https://trirouter.vercel.app) · 个人维护

**为 Claude Code、Codex、Antigravity 提供提示词路由与 agent 编排**

安装在每个提示词发送前的路由层：对单次请求决定使用哪个模型与推理力度、可并行多少 agent（带 token 预算）、匹配哪个共享技能、是否不可逆操作需先询问、以及回复语言。通过各工具的 hooks 或 MCP 工具接入，以按（模型，力度）生成的 worker agent 实现模型强制切换；无 API key 时用内置本地分类器兜底。Python 3.10+ 仅用标准库，git clone 后运行 install.py 交互安装，配置变更保留 .bak 备份。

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

- 每次请求决定模型、推理力度、并行 agent 数与技能匹配
- 通过 hooks/MCP 覆盖 Claude Code、Codex、Antigravity 的 CLI/桌面/远程界面
- 无 key 时本地分类器兜底，trirouter learn 可训练本地蒸馏模型
- 共享 ~/.skills 技能文件夹，接入前可用 SkillSpector 扫描并隔离

## 适用场景

- 在多个 coding agent 工具间统一路由策略与成本控制
- 让三个工具共享同一份技能文件夹并互相移交技能
- 限制不可逆操作的执行并保护进行中的工作不被覆盖

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: **trirouter** runs before every prompt you send to Claude Code, OpenAI Codex or Google Antigravity –
> L61: prompt ─► hook / MCP tool ─► trirouter/core.route()
> L76: **Model and effort are enforced, not suggested.** No tool lets a hook switch the running model, so trirouter

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/trirouter 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 41 --> 109
    line [46, 67, 71, 77, 78, 82, 84, 83, 85, 83, 84, 88, 87, 89, 91, 93, 95, 97, 98, 102, 104, 104]
```

2026-11-08 46 → 2026-12-08 104（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b85e14958eee` · [字段定义](../../DATASET.md)*
