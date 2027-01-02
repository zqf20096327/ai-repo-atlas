# cosmosomo/WebAI2PC

⭐ 113 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/cosmosomo/WebAI2PC) · [官网](https://github.com/cosmosomo/WebAI2PC/tree/main/docs/en) · 组织维护 · 中文 README

**自托管 MCP 网关：把 Gemini/ChatGPT 接入本地 PC 执行文件、Shell、Python 与 Office 任务**

开源自托管 MCP 服务器与本地控制台（Cosmos Studio），运行于 Windows/macOS/Linux，暴露带 OAuth 2.1 + PKCE 与 RFC 8707 受众隔离的 Streamable HTTP 端点，供 Gemini Web 与 ChatGPT Web 检查编辑本地代码库、执行无窗口 Shell/Python、读取 PDF 并就地修改 Word/Excel。提供 16 个核心工作区工具，含文件夹范围 L1–L4 护栏、会话目录锁、undo 快照与回收站恢复。复用既有网页订阅，无需另购 API key。Windows 发布包内嵌 Python 3.12，其余平台需 Python 3.10+。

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

- 通过 Streamable HTTP + OAuth 2.1/PKCE 端点连接 Gemini Web 与 ChatGPT Web 到本地 PC
- 16 个核心工具：AST 符号导航、多文件模糊补丁、Shell/Python 执行、保留格式的 .docx/.xlsx 就地编辑
- 安全机制：文件夹范围 L1–L4 护栏、sid 目录锁、undo 快照、回收站、托盘只读停止
- 支持本地 stdio 客户端（Claude Desktop、Cursor、Gemini CLI、Codex CLI）

## 适用场景

- 让网页版 Gemini/ChatGPT 直接读写本地代码库并跑测试
- 用既有订阅生成并验证本地 WebGL2 项目，不产生 API 费用
- 在移动端或定时任务中操控家里 PC 上的文件与脚本
- 通过 Claude Desktop/Cursor 等本地客户端以 stdio 方式使用本地工具

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L20: **WebAI2PC** (`cosmos-mcp`) is an open-source, self-hosted **Model Context Protocol (MCP)** server and local visual
> L53: |AI Host / Client|Official Account & Policy Requirement|WebAI2PC Endpoint|Capabilities Unlocked|
> L58: |**Local `stdio` Clients (Claude Desktop, Cursor, Gemini CLI, Codex CLI)**|Any desktop OS with Python `3.10+` (`man

## 星数曲线

```mermaid
xychart-beta
    title "cosmosomo/WebAI2PC 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 49 --> 118
    line [54, 70, 82, 91, 105, 111, 112, 113, 106, 107, 109, 106, 108, 109, 111, 112, 113, 113]
```

2026-12-04 54 → 2027-01-02 113（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a2103aba37f7` · [字段定义](../../DATASET.md)*
