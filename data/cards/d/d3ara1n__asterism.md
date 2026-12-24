# d3ara1n/asterism

⭐ 61 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/d3ara1n/asterism) · [官网](https://asterism.dearain.dev) · 个人维护 · 中文 README

**给 agent 用户的桌面画布工作台：组织资源与多智能体协作**

基于 Electron 的桌面 agent 环境：在画布上创建 agent，用有向链接挂载文件夹、笔记、终端、外部服务等资源，只有被链接的内容进入 agent 上下文。支持同会话多 agent 分工与消息传递、跨会话 Mesh 通道、有界子 agent 池，会话历史存于本地 SQLite 并可分支回溯。功能范式通过公开插件 SDK 加载，提供 macOS/Windows/Linux 安装包，无需账号或云端工作区。README 明确链接机制不是权限系统或 OS 沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 画布 + 有向链接决定 agent 可见与可用的资源范围
- 同会话多 agent 协作、agent 消息传递与子 agent 池
- 本地 SQLite 会话历史，可从早期回合分支
- 资源/工具/视图/agent 范式均通过公开 Plugin SDK 加载

## 适用场景

- 在同一画布上组织文件、终端与多个 agent 协作完成一项工作
- 让多个 agent 共享素材并交接任务，保留可回溯的分支历史
- 通过插件扩展自定义 agent 角色与技能
- 本地管理模型用量、token 与成本台账

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A desktop environment for you and your agents.
> L19: Asterism is a desktop agent environment. Create an agent directly on the canvas and link it to the folders, notes, 
> L59: After launching, configure a model provider in **Settings** (Anthropic, OpenAI, or compatible relays), start a sess

## 星数曲线

```mermaid
xychart-beta
    title "d3ara1n/asterism 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5 --> 66
    line [10, 13, 61]
```

2026-12-20 10 → 2026-12-24 61（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f90d5a4cbb88` · [字段定义](../../DATASET.md)*
