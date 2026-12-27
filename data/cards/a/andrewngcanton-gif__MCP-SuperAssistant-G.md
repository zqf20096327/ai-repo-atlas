# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 1,084 · TypeScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护 · 中文 README

**Chrome 扩展：把 Gemini Web/AI Studio 订阅接入本地 MCP 编码代理**

基于 MCP SuperAssistant v0.7.3 的社区增强分支，以 Chrome 扩展 + 本地代理形式运行：将用户已有的 Gemini Web / Google AI Studio 订阅连接到本地项目，通过 MCP 服务器读写文件、运行构建与测试，并自动执行多轮工具调用循环。针对 Gemini/AI Studio 做了批量并发与慢调用合并、历史回放拦截、跨会话结果隔离等处理；提供中英双语 UI、WebCodex 集成与可选 RTK 输出压缩。预构建 .zip 安装，无需源码构建；需自行准备 mcp-config.json 并启动上游本地代理。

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

- 通过 WebCodex 或任意标准 MCP 服务器直接读写本地项目并运行 shell 命令
- 多轮自动工具循环：批量并发与超 60 秒调用、防止历史回放与自动提交卡死
- 内置 Compact 指令与可选 RTK 压缩以减少上下文占用
- 中英双语 UI、最多 50 个自定义指令预设跨标签页同步

## 适用场景

- 用已有的 Gemini 订阅做本地编码循环：读码→改文件→跑构建测试→回填结果
- 让 Gemini / AI Studio 网页聊天直接操作本地代码库
- 在不额外支付 API 账单的情况下接入任意本地 MCP 服务器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Turn your Google AI Studio and Gemini Web subscription into a hands-free local AI coding agent with zero API-billin
> L23: **MCP SuperAssistant G** is a community-enhanced Chrome extension (based on MCP SuperAssistant v0.7.3) that plugs a
> L97: Web AI (Gemini / AI Studio) ←→ Browser Extension ←→ Local Proxy (SSE) ←→ WebCodex (Local Projects)

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 34 --> 1179
    line [129, 157, 210, 225, 309, 493, 617, 718, 760, 790, 817, 845, 892, 909, 945, 966, 981, 998, 1017, 1037, 1047, 1062, 1075, 1084]
```

2026-12-02 129 → 2026-12-27 1,084（+955）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `82b1d1ef81a1` · [字段定义](../../DATASET.md)*
