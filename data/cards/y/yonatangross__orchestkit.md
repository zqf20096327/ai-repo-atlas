# yonatangross/orchestkit

⭐ 321 · Shell · MIT · 推送 2026-12-14 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编程 agent 提供技能、子代理与防护钩子的插件**

以 Claude Code 插件形式分发的开发辅助资源集：35 个按需加载的技能（工作流、FastAPI、React 19、测试、安全、数据库设计）、29 个专职子代理（后端架构、前端、安全审计等）和 10 个仅做损害防护的钩子（密钥、破坏性命令、网络、输出脱敏）。同一插件适配 Cursor、Codex、Devin、OpenCode 等 8 个宿主，通过 skills.sh 或各宿主插件机制安装；Context7 MCP 为多数代理的前置依赖但需用户自行添加。MIT 许可、无账号，数据仅写入本地文件。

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

- 35 个技能按需加载、29 个专职子代理、10 个防护钩子，单一插件分发
- 同一插件覆盖 8 个编程 agent 宿主，附实测的支持矩阵
- 钩子仅做损害防护且不联网、不运行模型、不发送遥测
- /ork:setup 向导扫描仓库并推荐技能、写入 MCP 配置

## 适用场景

- 给 Claude Code 配置持久化的团队技术栈知识与工作流
- 在编码会话中拦截密钥泄漏和破坏性命令
- 在 Cursor/Codex/OpenCode 等宿主间复用同一套技能集

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L34: Pick the host you actually use. Claude Code is the full plugin (skills + agents + hooks). Cursor gets the same `ork

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 13 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 303 --> 322
    line [304, 305, 306, 309, 311, 312, 313, 315, 317, 318, 319, 320, 321]
```

2026-11-15 304 → 2026-12-14 321（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `c43ebb494eed` · [字段定义](../../DATASET.md)*
