# cosmosomo/WebAI2PC

⭐ 106 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/cosmosomo/WebAI2PC) · [官网](https://github.com/cosmosomo/WebAI2PC/tree/main/docs/en) · 个人维护 · 中文 README

**自托管远程 MCP 服务器：让 Gemini/ChatGPT 网页版操作本地 PC**

开源自托管的 Model Context Protocol 服务器（cosmos-mcp），附带本地可视化控制台 Cosmos Studio，运行于 Windows 10/11、macOS 与 Linux。通过 Streamable HTTP 与 OAuth 2.1 + PKCE、RFC 8707 受众隔离暴露 HTTPS 端点，使 Google Gemini Web（含任务模式、定时操作、移动端）与 OpenAI ChatGPT Web 能读写本地代码库、执行无窗口 shell/Python、查看 PDF/图片、原位编辑 Word/Excel，复用现有网页订阅，无需单独 API key。提供 16 个核心工具，含目录范围限制、会话目录锁、撤销快照与回收站机制。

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

- Streamable HTTP + OAuth 2.1 PKCE + RFC 8707 受众隔离的远程 MCP 端点
- 16 个核心本地工具：AST 导航、模糊补丁、无窗口 shell/Python、保留格式的 docx/xlsx 原位编辑
- 安全机制：L1–L4 目录范围防护、会话目录锁、history 撤销快照与 trash 恢复
- Windows 发布包内嵌 Python 3.12，解压即可启动

## 适用场景

- 让网页版 Gemini 或 ChatGPT 读写本地代码库并运行脚本
- 在对话中直接修改本地 Word/Excel 文件且保留格式
- 复用现有网页订阅对本地电脑执行自动化任务，不购 API key
- 通过 Claude Desktop/Cursor 等本地 stdio 客户端接入同一工具集

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: **WebAI2PC** (`cosmos-mcp`) is an open-source, self-hosted **Model Context Protocol (MCP)** server and local visual
> L11:  Supported Protocol: MCP Streamable HTTP and OAuth 2.1

## 星数曲线

```mermaid
xychart-beta
    title "cosmosomo/WebAI2PC 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 36 --> 120
    line [43, 54, 70, 82, 91, 105, 111, 112, 113, 106, 106]
```

2026-12-03 43 → 2026-12-17 106（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5d2a43db3150` · [字段定义](../../DATASET.md)*
