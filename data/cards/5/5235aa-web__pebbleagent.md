# 5235aa-web/pebbleagent

⭐ 124 · Python · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/5235aa-web/pebbleagent) · 个人维护 · 中文 README

**面向开发者的桌面 AI 编码 agent，带代码知识库与跨会话记忆**

基于 Tauri 2 + Vue 3 + Python 后端的桌面编码 agent：将仓库索引为章节化代码知识库并与源码同步，跨会话经验以 SQLite 账本按全文相关性召回，每次写入前快照、支持单文件或整体回滚，含三级权限模式、路径白名单与链式校验和审计日志。附带 ~517 KB 的 pebble.exe，以 CLI 和 MCP stdio 服务器（7 个工具）形式供其他 AI 客户端委派任务。Windows 提供内置后端的安装包，macOS 以 Web UI 模式运行。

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

- 仓库索引为章节化代码知识库并随项目演进同步
- 跨会话经验账本：更正与偏好按规则召回，无需额外模型调用
- 写入前快照与回滚（含回滚的撤销）及防篡改审计日志
- CLI + MCP stdio 服务器供 Claude Desktop/Claude Code 等外部客户端委派

## 适用场景

- 让 agent 索引并维护项目代码知识库后执行编码任务
- 在 Claude Desktop/Code 等客户端中通过 MCP 委派任务给 Pebble Agent
- 需要细粒度权限控制与审计日志的编码自动化
- 生成 HTML 页面并在预览中点击元素标注反馈迭代

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A light, extensible desktop AI agent with tools, skills, MCP servers, a self-maintained code knowledge base, and c
> L31: - **Code Knowledge Base (CKB).** The agent indexes your repository into a chaptered knowledge base, verifies it aga

## 星数曲线

```mermaid
xychart-beta
    title "5235aa-web/pebbleagent 星数(近 9 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-10"]
    y-axis "stars" 10 --> 134
    line [20, 58, 112, 119, 123, 124, 123, 124, 124]
```

2026-11-14 20 → 2026-12-10 124（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `df149f80194d` · [字段定义](../../DATASET.md)*
