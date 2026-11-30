# yonatangross/orchestkit

⭐ 312 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编码 agent 提供 115 个技能、36 个 agent、163 个钩子的插件集**

以 MIT 许可开源的技能与 agent 集合，面向 Claude Code、Cursor、Codex、Devin 等 8 个编码 agent 宿主，提供工作流技能（FastAPI、React、测试、安全、数据库设计等）、专家型 agent（后端架构、安全审计等）与 163 个生命周期钩子（预提交检查、git 保护、质量门）。安装经插件市场或 npx skills，支持 ork 稳定通道与 ork-alpha 跟踪 main。数据写本地文件，远程同步默认关闭、需自行配置端点；Context7 MCP 服务器为前置依赖但不随包分发。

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

- 115 个技能按需加载，含 33 个 ork-extras 附加参考技能（RAG、LangGraph、MCP）
- 163 个钩子覆盖 32 个生命周期事件，含密钥写入拦截与 git 保护
- 支持 8 个宿主的兼容矩阵，各宿主接线方式经过实测并留审计文档
- 遥测数据仅写本地文件，远程同步默认关闭且需用户自配端点

## 适用场景

- 让编码 agent 记住项目技术栈与规范，避免每次会话重复说明
- 在提交前自动执行测试、分支保护等质量门检查
- 在 Cursor/Codex 等宿主中复用同一套技能目录

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L17: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L33: Pick the host you actually use. Claude Code is the full plugin (skills + agents + hooks). Cursor gets the same `ork
> L107: |** 115 Skills**|82 in core `ork` (workflows, FastAPI, React 19, testing, security, database design) and 33 opt-in

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 15 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 297 --> 313
    line [298, 299, 300, 298, 300, 301, 302, 303, 304, 305, 306, 309, 311, 312, 312]
```

2026-10-28 298 → 2026-11-30 312（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `67e4ae850747` · [字段定义](../../DATASET.md)*
