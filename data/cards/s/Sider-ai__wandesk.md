# Sider-ai/wandesk

⭐ 73 · JavaScript · ISC · 推送 2026-12-22 · [GitHub](https://github.com/Sider-ai/wandesk) · [官网](https://wandesk.ai) · 组织维护 · 中文 README

**本地优先的 AI 桌面环境：内置 agent 可为用户编写应用**

基于 Electron、React 和 Node.js 内核（node:sqlite）构建的本地桌面，无需账号启动，文件、应用数据、对话与模型设置均存于本机。核心机制：每个应用是一个 Worker 站点，用户可通过 Codex 或 Claude Code 打开应用源码目录，或让内置助手使用 app_source 工具编辑应用，重建后刷新窗口。包含视觉任务流、窗口助手、活动管理器、20 个前端应用和十种界面语言。模型接入采用 BYOK 方式，API key 以明文存于本地 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个应用是 Worker 站点，内置 agent 可通过 app_source 工具为用户编写应用
- BYOK 方式接入模型端点，key 存储于本地 SQLite
- 本地优先：无需账号启动，数据保留在本机
- 视觉任务流、窗口助手、活动管理器与十种界面语言

## 适用场景

- 让内置 AI 助手按需求改写或生成桌面应用
- 本地管理对话、文件与应用数据而不上传云端
- 在 Codex/Claude Code 中编辑应用源码后一键重建

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: A local desktop built with Electron, React and a Node.js kernel using `node:sqlite`. It starts without an account. F
> L22: The first launch copies missing app directories to `~/.wandesk/apps/`. An existing directory is left untouched, inc

## 星数曲线

```mermaid
xychart-beta
    title "Sider-ai/wandesk 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-02", "2026-12-10", "2026-12-21", "2026-12-23"]
    y-axis "stars" 72 --> 76
    line [73, 74, 75, 74, 73, 73]
```

2026-11-24 73 → 2026-12-23 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b7cf554e6dc9` · [字段定义](../../DATASET.md)*
