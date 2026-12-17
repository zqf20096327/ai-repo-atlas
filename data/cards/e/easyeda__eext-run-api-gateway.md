# easyeda/eext-run-api-gateway

⭐ 147 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/easyeda/eext-run-api-gateway) · 组织维护 · 中文 README

**为 AI 编程工具提供 WebSocket 网关桥接嘉立创EDA 专业版**

嘉立创EDA 专业版的扩展，在 EDA 与 AI 编程工具之间提供 WebSocket 桥接服务：启动时扫描端口 49620-49629 发现 Bridge Server，通过握手验证服务身份，支持心跳检测、断线自动重连与指数退避重试。接收来自 AI 的代码请求后在 EDA 环境中执行并返回结果。需配合 easyeda-api Skill 使用，该 Skill 负责启动 Bridge Server 并提供 API 文档。运行需 Node.js 22 LTS 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动扫描端口范围 49620-49629 发现并连接 Bridge Server
- 心跳检测与断线自动重连，3s→30s 指数退避持续重试
- 接收 AI 代码请求，在 EDA 环境中执行并返回结果
- 提供 Reconnect / Stop Connection / 自动连接切换等菜单操作

## 适用场景

- 让 AI 编程工具读写和检查嘉立创EDA 中的原理图
- 通过对话让 AI 按 easyeda-api skill 绘制电路（如 NE555 最小系统）
- 在 EDA 与 AI 工具之间建立可自动恢复的 WebSocket 连接

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: 嘉立创EDA 专业版扩展 — 为 AI 编程工具（OpenCode、Claude Code、Cursor、Cline、Continue、Windsurf、WorkBuddy、QwenCode、KimiCode、Trae 等）提供 W
> L14: - 🤖 **代码执行** — 接收来自 AI 的代码请求，在 EDA 环境中执行并返回结果

## 星数曲线

```mermaid
xychart-beta
    title "easyeda/eext-run-api-gateway 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 115 --> 147
    line [117, 119, 121, 123, 124, 127, 131, 132, 134, 135, 137, 139, 140, 142, 145, 145]
```

2026-11-18 117 → 2026-12-17 145（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a7f56ad0aaa2` · [字段定义](../../DATASET.md)*
