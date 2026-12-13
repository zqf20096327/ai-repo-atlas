# yonatangross/orchestkit

⭐ 320 · Shell · MIT · 推送 2026-12-12 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编码代理提供 51 个技能、29 个代理与 10 个钩子的插件包**

以 Claude Code 插件形式分发（marketplace 安装），提供 51 个按需加载的技能（工作流、FastAPI、React 19、测试、安全、数据库设计）、29 个专职代理（后端架构师、安全审计员等）与 10 个仅做危害防护的钩子（密钥、破坏性命令、网络、输出脱敏）。同一插件以 ork-codex、ork-agy 等打包形式适配 Cursor、Codex、Devin、Pi、Antigravity 等宿主，并给出各宿主支持矩阵与实测数据。钩子无网络调用、无遥测，数据仅写本地文件；Context7 MCP 为推荐的前置依赖但不随包分发。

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

- 51 个技能按需加载，29 个专职代理路由任务
- 10 个钩子仅做危害防护（密钥、破坏性命令、输出脱敏），无网络调用与遥测
- 同一插件打包适配 8 个编码代理宿主，附实测支持矩阵
- /ork:setup 向导扫描仓库、推荐技能并写入 MCP 配置

## 适用场景

- 让 Claude Code 会话持久记住我的技术栈与工程模式
- 通过 /ork:implement 用并行代理完成全栈实现
- 在 Cursor、Codex 等其他编码代理中复用同一套技能
- 用钩子拦截密钥泄露与破坏性命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L34: Pick the host you actually use. Claude Code is the full plugin (skills + agents + hooks). Cursor gets the same `ork
> L42: |Claude Code|51|29|10|plugin (CLI)|Claude Code 2.1.336 or newer|

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 13 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 302 --> 321
    line [303, 304, 305, 306, 309, 311, 312, 313, 315, 317, 318, 319, 320]
```

2026-11-14 303 → 2026-12-13 320（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a54b333725c5` · [字段定义](../../DATASET.md)*
