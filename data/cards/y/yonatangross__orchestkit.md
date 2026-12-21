# yonatangross/orchestkit

⭐ 324 · Shell · MIT · 推送 2026-12-20 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编程 agent 提供技能、代理与钩子的插件集**

以单个插件（ork）形式分发 35 个技能、30 个专用 agent 和 9 个钩子，为编程 agent 提供生产模式知识、任务路由与安全防护。技能按需加载；钩子仅做危害预防（密钥、破坏性命令、输出脱敏），无网络调用与遥测。支持 Claude Code 全量插件，Cursor/Codex/Devin 等八个宿主按实测矩阵提供不同程度支持；Context7 MCP 服务器为 25 个 agent 的前置条件，需用户自行配置。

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

- 单插件提供 35 skills、30 agents、9 hooks，技能按需加载
- 9 个钩子仅做危害预防：密钥拦截、破坏性命令拦截、输出脱敏
- 八个编程 agent 宿主的支持矩阵带实测日期与证据文档
- 钩子无网络调用、无模型调用、无遥测，数据仅写本地文件

## 适用场景

- 让 Claude Code 记住团队的 FastAPI/测试/提交规范，无需每次会话重复解释
- 在提交、部署前用钩子拦截密钥泄漏与破坏性命令
- 为 PR 审查、issue 修复等流程调用专门的 agent

## 场景标签

`Agent 框架` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L18: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L106: |** 35 Skills**|Workflows, FastAPI, React 19, testing, security, database design, loaded on-demand with zero overh

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 16 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 304 --> 325
    line [305, 306, 309, 311, 312, 313, 315, 317, 318, 319, 320, 321, 322, 323, 324, 324]
```

2026-11-22 305 → 2026-12-21 324（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a3f6e0c34c5b` · [字段定义](../../DATASET.md)*
