# yonatangross/orchestkit

⭐ 318 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编码 agent 提供技能、子代理与钩子的插件包**

以插件形式为 Claude Code、Cursor、Codex 等 8 个编码 agent 提供可复用的技能（SKILL.md）、33 个专用子代理（后端架构、安全审计等角色）与 129 个生命周期钩子（提交前检查、git 保护、密钥写入拦截等），目标是让 agent 持久掌握项目的技术栈与规范，免去每次会话重复说明。按宿主能力提供不同的安装通道（plugin、npx skills、ork-codex 等），钩子数据默认写入本地文件，远程同步默认关闭。依赖 Context7 MCP 服务器作为部分代理的前置条件。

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

- 67 技能、33 代理、129 钩子，按宿主支持矩阵分渠道分发
- 钩子覆盖 27 个生命周期事件，含密钥拦截、git 安全、质量门禁
- 数据默认仅写本地文件，远程同步需用户显式配置端点
- MIT 许可、无需账号，提供 ork-alpha 跟踪 main 分支通道

## 适用场景

- 让 Claude Code 记住团队的 FastAPI/React 等技术栈规范
- 用钩子自动拦截违规提交并强制提交前跑测试
- 在 Cursor/Codex 等宿主复用同一套技能目录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L41: |Claude Code|65 + 2 ork-extras|33|129|plugin (CLI)|Claude Code 2.1.332 or newer|

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 13 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09"]
    y-axis "stars" 300 --> 319
    line [301, 302, 303, 304, 305, 306, 309, 311, 312, 313, 315, 317, 318]
```

2026-11-10 301 → 2026-12-09 318（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7c33a446fc7d` · [字段定义](../../DATASET.md)*
