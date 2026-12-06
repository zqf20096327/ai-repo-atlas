# yonatangross/orchestkit

⭐ 317 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编码 agent 提供 114 技能、36 agent、162 hook 的插件包**

OrchestKit 是面向编码 agent 的开源（MIT）插件集合，为 Claude Code、Cursor、Codex 等 8 个宿主提供 skills（工作流、FastAPI、React 19、测试、安全、数据库设计）与专家 agent（后端架构、安全审计等），并在 Claude Code 中通过 162 个 hook 实现提交前检查、git 保护与质量门控。核心定位是给 agent 注入持久化的工程模式知识，避免每次会话重复解释技术栈。要求宿主为较新版本；Context7 MCP 服务器是 31 个 agent 的前置条件，但需用户自行配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 114 个按需加载的 skills 与 36 个专家 agent
- 162 个 hook 覆盖 32 个生命周期事件（密钥写入拦截、git 安全、质量门控）
- 支持 8 个宿主（Claude Code/Cursor/Codex/Devin 等）并提供各宿主支持矩阵
- /ork:setup 向导扫描仓库并写入 MCP 配置

## 适用场景

- 让 Claude Code 持久记住我的技术栈与编码规范
- 在提交前自动跑测试并拦截违规提交
- 为编码 agent 配置 RAG、LangGraph、MCP 等参考技能

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L107: |** 114 Skills**|81 in core `ork` (workflows, FastAPI, React 19, testing, security, database design) and 33 opt-in

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 14 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 297 --> 318
    line [298, 300, 301, 302, 303, 304, 305, 306, 309, 311, 312, 313, 315, 317]
```

2026-11-06 298 → 2026-12-06 317（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ab0980e03b40` · [字段定义](../../DATASET.md)*
