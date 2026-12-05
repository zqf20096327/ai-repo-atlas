# 5235aa-web/pebbleagent

⭐ 124 · Python · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/5235aa-web/pebbleagent) · 个人维护 · 中文 README

**桌面端个人 AI agent：工具、技能、MCP 与跨会话记忆**

基于 Tauri 2 + Vue 3 + Python 后端的桌面 AI agent，提供代码知识库索引与同步、跨会话经验账本（SQLite 存储、全文相关性召回）、写前快照与回滚、三级权限模式与链式校验和审计日志。附带约 517 KB 的独立 pebble.exe，作为 CLI 与 MCP stdio 服务器（7 个工具）供其他 AI 客户端委派任务。Windows 提供内置后端的安装包；macOS 经验证运行于 Web UI 模式，Linux 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 独立 pebble.exe 提供 CLI 与 MCP stdio 服务器（7 个自描述工具）
- 跨会话经验账本：规则驱动的捕获与召回，不额外调用模型
- 每次写入前快照，支持单文件或整组变更回滚及撤销
- MCP 服务器经 sha256 校验安装并按项目批准启动

## 适用场景

- 让 agent 索引并持续同步本地代码仓库的知识库
- 通过 Claude Desktop 等客户端把任务委派给 Pebble Agent
- 需要权限控制与审计日志的 agent 文件写入操作
- 在 HTML 沙箱预览中标注元素让 agent 迭代页面

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **A light, extensible desktop AI agent with tools, skills, MCP servers, a self-maintained code knowledge base, and c
> L32: - **External agent orchestration (CLI & MCP Server).** Ships with a lightweight standalone `pebble.exe` (~517 KB) s

## 星数曲线

```mermaid
xychart-beta
    title "5235aa-web/pebbleagent 星数(近 9 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-05"]
    y-axis "stars" 10 --> 134
    line [20, 58, 112, 119, 123, 124, 123, 124, 124]
```

2026-11-14 20 → 2026-12-05 124（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `f7b400c89c4e` · [字段定义](../../DATASET.md)*
