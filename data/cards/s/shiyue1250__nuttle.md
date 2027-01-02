# shiyue1250/nuttle

⭐ 15 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/shiyue1250/nuttle) · [官网](https://nuttle.dev/en/) · 个人维护 · 中文 README

**把群聊与浏览内容存成本地知识库并经 MCP 供 AI 客户端使用的桌面应用**

跨平台收集你浏览、聊天、观看的内容（帖子、群聊、带转写的视频、邮件、本地文件）存为本地可检索库，并运行本地 MCP 服务器（仅 localhost）供 Claude Code、Codex、Cursor 等客户端读写这些上下文。内置 Bot 可将请求拆为清单并逐步执行，输出带原文引用；支持项目绑定、定时任务、逐步审批权限、手机端配对审批与加密同步。桌面端 AGPL-3.0 开源，移动端与服务器不开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器（streamable HTTP）供任意 MCP 客户端接入
- 内置 Bot 拆解请求为清单，输出带原文引用，无法匹配的引述被丢弃
- 语音转写可运行本地模型，库数据可导出为开放格式
- 桌面端 AGPL-3.0 开源，支持从源码构建与 Docker 运行无窗口模式

## 适用场景

- 让 Claude Code 检索我今天看过的帖子并整理功能需求清单
- 在手机上批准 AI 任务的执行步骤并查看结果
- 把群聊中的反馈沉淀为可检索的项目知识库

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L10:  shiyue1250/nuttle MCP server Listed on mcpservers.org
> L43: Nuttle runs a local MCP server (streamable HTTP, localhost only) while the app is open:

## 星数曲线

```mermaid
xychart-beta
    title "shiyue1250/nuttle 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 16
    line [11, 14, 12, 14, 15, 15]
```

2026-12-16 11 → 2027-01-02 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `22578296c910` · [字段定义](../../DATASET.md)*
