# fimgu/endurance

⭐ 4 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/fimgu/endurance) · 个人维护

**在 TARS 集群上操作 agent 的桌面客户端**

Endurance 是连接 TARS 部署的桌面客户端，基于 Tauri 与 SolidJS 构建。用户选择 profile 与 workspace、发送任务、跟踪回复并响应审批请求；Details 面板提供运行历史、agent 树、结果、artifacts 与只读桌面/终端视图。客户端遵循 TARS v1 契约，集群需自行提供 worker、workspace 访问、隔离与授权；本地提供 fixture 与 macOS 本地模型两种无集群的试用方式。安装需 Node.js LTS、npm、Rust 与 Tauri 平台依赖。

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

- 桌面端发送任务、跟踪回复并处理审批请求
- Details 面板提供运行历史、agent 树与 artifacts 查看
- 支持 bearer token 认证、SSE 流式会话与 macOS Keychain 存储令牌
- 提供 fixture 模式与 macOS 本地模型模式用于无集群试用

## 适用场景

- 连接 TARS 集群提交并跟踪开发任务
- 在第二个窗口审批或拒绝等待中的请求
- 离线探索界面或用本地模型试用聊天功能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Endurance is a desktop client for TARS. Choose a profile and workspace, send a task, follow the reply and answer req
> L5: The client targets the merged TARS v1 contract. A TARS deployment must provide the workers, workspace access, isolat
> L15: |Connect to your cluster|Run `npm run tauri -- dev` or open the bundled app. Choose **Connect to TARS** and enter t

## 星数曲线

```mermaid
xychart-beta
    title "fimgu/endurance 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cf18a0e49075` · [字段定义](../../DATASET.md)*
