# 5235aa-web/pebbleagent

⭐ 124 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/5235aa-web/pebbleagent) · 个人维护 · 中文 README

**给开发者的桌面编码 Agent：工具、技能、MCP 与代码知识库**

以 Tauri 2 + Vue 3 + Python 后端构建的桌面 AI Agent，面向开发者的编码场景。核心机制包括：仓库索引成分章代码知识库并与源码同步、跨会话经验账本（SQLite，按全文相关性召回，规则驱动不额外调用模型）、写入前快照与回滚、三级权限模式与链式校验审计日志、按模型分时计价的成本追踪。提供独立 pebble CLI 与 MCP stdio 服务器，供 Claude Desktop、Claude Code 等外部 AI 客户端委派任务；Windows 提供打包安装器，macOS 走 Web UI 源码模式，Linux 同流程未测试。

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

- 代码知识库：索引仓库、对照源码校验并随项目演进同步
- 独立 pebble CLI + MCP stdio 服务器（7 个自描述工具）供外部 AI 客户端委派任务
- 跨会话经验账本按全文相关性召回修正与偏好，规则驱动无额外模型调用
- 写入前快照、单文件/整套变更回滚及撤销，配链式校验审计日志

## 适用场景

- 让 Agent 索引并维护项目代码知识库后执行编码任务
- 在 Claude Desktop / Claude Code 等客户端中通过 MCP 把任务委派给 Pebble Agent
- 通过权限规则、路径白名单与审计日志约束 Agent 的敏感操作
- 生成 HTML 页面后在沙箱预览中标注并让 Agent 迭代修改

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A light, extensible desktop AI agent with tools, skills, MCP servers, a self-maintained code knowledge base, and c
> L31: - **Code Knowledge Base (CKB).** The agent indexes your repository into a chaptered knowledge base, verifies it aga
> L32: - **External agent orchestration (CLI & MCP Server).** Ships with a lightweight standalone `pebble.exe` (~517 KB) s

## 星数曲线

```mermaid
xychart-beta
    title "5235aa-web/pebbleagent 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-18"]
    y-axis "stars" 118 --> 125
    line [119, 123, 124, 123, 124, 124]
```

2026-11-19 119 → 2026-12-18 124（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `5cf017a59fae` · [字段定义](../../DATASET.md)*
