# 5235aa-web/pebbleagent

⭐ 124 · Python · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/5235aa-web/pebbleagent) · 个人维护 · 中文 README

**面向个人用户的桌面 AI agent：工具、技能、MCP 与跨会话记忆**

基于 Tauri 2 + Vue 3 + Python 后端的桌面 agent 应用，核心功能包括：将代码仓库索引为章节化知识库（CKB）并随项目同步、基于 SQLite 的跨会话经验账本（规则驱动，无需额外模型调用）、写前快照与回滚、三级权限模式与链式校验和审计日志、MCP 服务器管理（sha256 校验、按项目审批）、实时计费统计（含中国节假日峰谷价格）、沙箱 HTML 预览与元素批注反馈。Windows 提供打包安装包，macOS 以 Web UI 模式运行。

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

- 代码知识库：仓库索引、章节化组织、与源码同步
- 跨会话经验账本：全文本相关性召回，捕获与召回靠规则不靠额外模型调用
- MCP 服务器经 sha256 校验安装，按项目审批后启动
- 三级权限模式 + 防篡改审计日志（链式校验和）

## 适用场景

- 让 agent 在本地工作区中读写代码并保留偏好与约束记忆
- 通过 MCP 面板安装与管理多协议 MCP 服务器
- 生成 HTML 页面并在预览中点击元素批注让 agent 迭代
- 需要每次敏感操作有审计日志与可回滚快照的场景

## 场景标签

`AI 助手` `编码 Agent` `Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A light, extensible desktop AI agent with tools, skills, MCP servers, a self-maintained code knowledge base, and c
> L27: - **Code Knowledge Base (CKB).** The agent indexes your repository into a chaptered knowledge base, verifies it aga
> L65: 3. Open **Settings** in the app to configure your LLM provider & API key (or edit `llm_providers.json` in `%USERPRO

## 星数曲线

```mermaid
xychart-beta
    title "5235aa-web/pebbleagent 星数(近 9 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03"]
    y-axis "stars" 10 --> 134
    line [20, 58, 112, 119, 123, 124, 123, 124, 124]
```

2026-11-14 20 → 2026-12-03 124（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `d4992c2c2248` · [字段定义](../../DATASET.md)*
