# Vijay00891/AI-mode-CLI

⭐ 5 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Vijay00891/AI-mode-CLI) · 个人维护

**捕获 Google AI Mode 回答并在本地 CLI/聊天界面中使用的桥接工具**

由三部分组成：一个 Node 本地 hub（队列、聊天记录、文件上传、阅读界面）、一个运行在专用 Chrome 配置上的扩展，以及一个 npm 发布的编码 CLI。扩展以人工审批的方式把 Google AI Mode 的回答抓取回本地存储，无 API key、无远程日志。聊天上下文按 6,000 字符预算组装，支持文本/PDF/Office/图片附件（最多 6 个文件）。hub 仅绑定 127.0.0.1，文档声明其为个人本地工具、未做网络暴露加固。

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

- 通过专用 Chrome 配置文件捕获 Google AI Mode 回答，无 API key
- 本地 hub 提供聊天工作区、队列管理与 HTTP API（/ask、/chats 等）
- 支持文本、PDF、DOCX、XLSX、PPTX 及图片附件（6 文件/8MB 单个/12MB 总量）
- 配置文件审批机制需勾选并输入 AIMODE-PROFILE 才启用抓取

## 适用场景

- 在本地 CLI 或聊天界面中调用 Google AI Mode 的回答
- 将带文件附件的问题发给 AI Mode 并保存带来源的回答
- 本地归档并检索历史 AI Mode 对话

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Personal AI Mode capture: Google AI Mode answers are captured by a dedicated
> L46: npm install -g aimode-cli

## 星数曲线

```mermaid
xychart-beta
    title "Vijay00891/AI-mode-CLI 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-09 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `7af4efed3848` · [字段定义](../../DATASET.md)*
