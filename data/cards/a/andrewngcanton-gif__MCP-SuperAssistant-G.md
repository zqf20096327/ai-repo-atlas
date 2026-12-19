# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 966 · TypeScript · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护 · 中文 README

**把 Gemini 网页版/AI Studio 订阅接入本地编码 agent 的 Chrome 扩展**

基于 MCP SuperAssistant v0.7.3 的社区增强版 Chrome 扩展，将已有的 Gemini Web / Google AI Studio 订阅接入本地项目：通过本地代理与 WebCodex 或任意标准 MCP 服务器连接，实现读代码、改文件、运行构建测试并把结果回传给聊天，支持自动执行/插入/提交的多轮工具循环。提供零构建 .zip 安装、Windows/macOS/Linux 启动脚本、中英双语 UI、RTK 输出压缩与 Compact 指令控制上下文。依赖已有的 Gemini 订阅或 AI Studio 免费额度，本地代理与 WebCodex 需另行配置运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议让 Gemini 网页聊天直接读写本地项目并运行 shell 命令
- 多轮自动工具循环：批处理并发与超 60 秒调用、阻止历史重放、聊天切换隔离
- 兼容任意标准 MCP 服务器，内置 WebCodex 集成与 RTK 输出压缩
- 零构建 .zip 安装，中英文 UI 自动跟随浏览器语言

## 适用场景

- 用已有的 Gemini 订阅在本地项目上跑编码 agent 而不付 API 账单
- 在 AI Studio/Gemini 聊天里让模型批量执行读码、改文件、跑测试
- 把多个本地 MCP 服务器通过一个 SSE 端点接入网页聊天

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: **MCP SuperAssistant G** is a community-enhanced Chrome extension (based on MCP SuperAssistant v0.7.3) that plugs a
> L27: 3. **Zero-build `.zip` install that works with any MCP server.** Extract the `.zip` and load it in Chrome with no G
> L97: Web AI (Gemini / AI Studio) ←→ Browser Extension ←→ Local Proxy (SSE) ←→ WebCodex (Local Projects)

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 46 --> 1049
    line [129, 157, 210, 225, 309, 493, 617, 718, 760, 790, 817, 845, 892, 909, 945, 966]
```

2026-12-02 129 → 2026-12-19 966（+837）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8f0131be9d7c` · [字段定义](../../DATASET.md)*
