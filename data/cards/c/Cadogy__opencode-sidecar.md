# Cadogy/opencode-sidecar

⭐ 10 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Cadogy/opencode-sidecar) · [官网](https://www.opencodesidecar.com/) · 个人维护

**OpenCode 编程 agent 的 VS Code/Cursor 聊天侧栏 GUI**

一个开源 VS Code 扩展，把 OpenCode 2.x 编程 agent 以聊天侧栏形式嵌入编辑器。通过 OpenCode 本机 v2 HTTP API 通信，会话、模型、providers、权限规则仍归属 OpenCode，可在终端 UI 与 Sidecar 间互通。功能覆盖：每个 prompt 的时间线（工具调用、diff、思考时长）、实时 subagent、逐 hunk Keep/Undo、Ask/Balanced/Auto 审批模式、@ 提及、fork/rewind、Budget Guard 成本与步数上限。为非官方独立社区项目，需 OpenCode 2.x 后台服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OpenCode v2 HTTP API，与终端 UI 双向跟随会话状态
- 每个 prompt 一条时间线：工具调用 IN/OUT、diff、subagent 实时活动
- 逐 hunk Keep/Undo 审查，Budget Guard 按成本或步数停止任务
- Ask/Balanced/Auto 三种审批模式，权限请求在输入框处原位应答

## 适用场景

- 在 VS Code 侧栏里查看并控制 OpenCode agent 的每一步操作
- 逐条审查并保留或撤销 agent 对代码的改动
- 同时开多个会话，任务完成或需要输入时收到通知

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An OpenCode chat sidebar and GUI for VS Code.** Sidecar for OpenCode is a free, open-source extension that puts th
> L15: - **Built on OpenCode's own API.** Sidecar talks to the OpenCode 2 service on your machine through its v2 HTTP API.

## 星数曲线

```mermaid
xychart-beta
    title "Cadogy/opencode-sidecar 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-15", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 11
    line [6, 7, 8, 9, 10, 10]
```

2026-12-04 6 → 2027-01-02 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5f3f13211795` · [字段定义](../../DATASET.md)*
