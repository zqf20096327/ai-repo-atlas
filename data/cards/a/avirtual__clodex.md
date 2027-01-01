# avirtual/clodex

⭐ 143 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/avirtual/clodex) · [官网](https://github.com/avirtual/clodex/releases/latest) · 个人维护

**给开发者管理多机 Claude Code/Codex agent 会话的桌面终端管理器**

一个面向 coding agent 会话的管理器：把 Claude Code、Codex、Muse Code、clodent 会话以终端形式运行，并叠加三层机制——侧边栏展示每个会话的状态（上下文占用、权限等待、未读消息、文件改动 diff）、IPC 消息总线让 agent 之间通过 [agent:dm]/[agent:spawn] 等文本意图互相协调、peer wire 把远程 Linux 机器上的会话纳入同一 fleet。核心为无 Electron 依赖的引擎，另有 macOS 桌面应用、Linux headless 节点、浏览器 GUI 与 kubectl 风格的 clodexctl 命令行三种入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 侧边栏展示会话上下文占用、缓存热度与 diff 查看器
- 文本意图协议实现 agent 间消息、spawn、记忆与提醒
- 跨机器 peer wire 与 kubectl 语法的 clodexctl 客户端
- 插件系统与 wirescope 逐轮 token/成本遥测

## 适用场景

- 在一台 Mac 上同时管理多个 coding agent 会话
- 让多个 agent 通过消息总线协作跑工单与评审
- 把远程 Linux 服务器上的 agent 会话纳入本地侧边栏
- 按团队角色与 worktree 组织 agent 工单流程

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: Clodex runs Claude Code, Codex, Muse Code and clodent sessions as terminals and adds three layers around them: a si
> L53: The core is an Electron-free **engine** (sessions, messaging, persistence, the peer wire) with three frontends: the

## 星数曲线

```mermaid
xychart-beta
    title "avirtual/clodex 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-30", "2027-01-01"]
    y-axis "stars" 138 --> 144
    line [139, 140, 141, 142, 143, 143]
```

2026-12-03 139 → 2027-01-01 143（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a6472a779942` · [字段定义](../../DATASET.md)*
