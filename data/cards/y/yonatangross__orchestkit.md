# yonatangross/orchestkit

⭐ 327 · Shell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**给 Claude Code 等编码 agent 提供技能、agent 与 hook 的开源插件集**

以 Claude Code 插件形式分发的工具集（ork），包含 35 个技能、30 个专用 agent 与 10 个 hook，用于给编码 agent 注入持久化的工程模式知识，并覆盖评审、测试、安全与记忆环节。hook 仅做防护类拦截（密钥、破坏性命令、网络执行、输出脱敏），不联网、不跑模型、不发遥测。除 Claude Code 外，同一套技能还打包适配 Cursor、Codex、Devin、OpenCode 等宿主，各宿主支持程度在 README 中以实测矩阵标注。需 Claude Code 2.1.350+ 才能用全部功能，Context7 MCP 为 25 个 agent 的前置依赖但需用户自行配置。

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

- 一个插件包含 35 技能、30 agent、10 hook
- 10 个 hook 提供命令防护、秘密掩码与 MCP 输出脱敏
- 8 个宿主（Claude Code/Cursor/Codex/Devin 等）的实测支持矩阵
- hooks 仅写本地文件，无网络调用与遥测

## 适用场景

- 让 Claude Code 记住团队的技术栈与编码模式，不必每次会话重复解释
- 在提交前自动跑测试并拦截危险命令与密钥泄露
- 把同一套技能装到 Cursor/Codex/OpenCode 等不同编码 agent

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L42: |Claude Code|35|30|10|plugin (CLI)|Claude Code 2.1.350 or newer|
> L106: |** 35 Skills**|Workflows, FastAPI, React 19, testing, security, database design. Each session carries the names a

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 311 --> 328
    line [312, 313, 315, 317, 318, 319, 320, 321, 322, 323, 324, 325, 327, 327]
```

2026-11-30 312 → 2026-12-29 327（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e89ba29ab89b` · [字段定义](../../DATASET.md)*
