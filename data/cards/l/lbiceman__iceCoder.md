# lbiceman/iceCoder

⭐ 85 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lbiceman/iceCoder) · 个人维护 · 中文 README

**自托管 AI 编码 agent，提供桌面与移动端界面**

自托管的 AI 编码 agent，以模型主导的 Harness 循环为核心：模型自行决定读文件、改代码、运行命令，支持 Plan 模式、子代理（并行、写租约、worktree 隔离）、定时任务、文件记忆与 MCP。界面含 Electron 桌面端与同 bundle 的移动 H5，覆盖工作台、检查点回滚、token 统计、Git 变更审查与内嵌浏览器预览。Windows 提供一键安装包，也可经 Node.js 22+ 从源码或 CLI 运行；从源码构建桌面端需要 C++ 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型主导 Harness 循环与权限规则（allow/confirm/deny、Shell 沙箱）
- 子代理系统：并行 task 调用、写租约、worktree 隔离、代理团队审批流
- 意图检查点与逐轮回滚，GUI 预览文件变更
- 桌面与移动 H5 共用一套 bundle，含定时任务与记忆图谱

## 适用场景

- 本地自托管一个可读改代码、跑命令的编码 agent
- 用子代理并行拆分任务并审查 Git 变更
- 在手机浏览器上继续同一实例的编码会话
- 设置定时任务周期性向 agent 发送提示词

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Self-hosted AI coding agent for desktop and mobile.** Model-led agent loop with Plan mode, sub-agents, scheduled t
> L84: Like Codex, Claude Code, and OpenCode, **Harness** is one loop: the model decides when to read files, edit code, an

## 星数曲线

```mermaid
xychart-beta
    title "lbiceman/iceCoder 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 84 --> 86
    line [85, 85]
```

2026-12-02 85 → 2026-12-31 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2323cfc2d02d` · [字段定义](../../DATASET.md)*
