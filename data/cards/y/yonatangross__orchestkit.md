# yonatangross/orchestkit

⭐ 315 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编码代理提供技能、子代理与钩子的插件包**

MIT 许可的开源插件市场：面向 Claude Code、Cursor、Codex 等 8 个编码代理宿主，提供 81 个核心技能（FastAPI、React 19、测试、安全、数据库设计等）、33 个可选参考技能（RAG、LangGraph、MCP）、36 个专家子代理与 162 个生命周期钩子（预提交检查、git 保护、质量门）。钩子写入本地 JSONL 事件与遥测日志，默认无远程同步；推荐但自带不了的 Context7 MCP 服务器需用户自行配置。按宿主支持矩阵给出各安装通道。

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

- 114 技能、36 子代理、162 钩子，按宿主支持矩阵区分功能覆盖
- 钩子跨 32 个生命周期事件，覆盖密钥写入阻断、git 安全、文件大小限制
- 数据写入本地文件，无编译进产品的远程端点，遥测默认关闭
- 提供 Claude Code 插件市场、Cursor 插件、npx skills.sh 三类安装通道

## 适用场景

- 让 Claude Code 跨会话记住项目的技术栈与编码模式
- 为编码代理加装预提交质量门与 git 保护钩子
- 按宿主（Cursor/Codex/Devin 等）选择性安装技能包

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L41: |Claude Code|81 + 33 ork-extras|36|162|plugin (CLI)|Claude Code 2.1.332 or newer|
> L107: |** 114 Skills**|81 in core `ork` (workflows, FastAPI, React 19, testing, security, database design) and 33 opt-in

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 297 --> 316
    line [300, 298, 300, 301, 302, 303, 304, 305, 306, 309, 311, 312, 313, 315]
```

2026-11-02 300 → 2026-12-05 315（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `85f0241554f1` · [字段定义](../../DATASET.md)*
