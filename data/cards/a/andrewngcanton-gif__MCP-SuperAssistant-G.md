# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 1,159 · TypeScript · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护 · 中文 README

**把 Gemini Web / AI Studio 订阅变成可操作本地项目的 coding agent**

基于上游 MCP SuperAssistant v0.7.3 的社区增强 Chrome 扩展：在 Gemini Web 与 Google AI Studio 聊天页注入 MCP 工具调用能力，通过本地代理或 WebCodex 让模型读取/编辑本地文件、运行构建与测试，并做多轮自动工具调用循环。机制上支持批量并发与慢调用、阻止历史消息重放、可选 RTK 输出压缩与 Compact 指令控制上下文；预构建 .zip 安装无需源码构建，兼容任意标准 MCP 服务器。依赖已有 Gemini/AI Studio 订阅，不含独立 API 计费。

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

- 复用 Gemini Web / AI Studio 订阅与免费额度，无需单独 API 账单
- 多轮工具调用循环：批量并发与 >60s 慢调用、阻止历史重放
- 兼容任意标准 MCP 服务器（Streamable HTTP/SSE/WebSocket/stdio 经代理）
- 零构建 .zip 安装，内置 Windows/macOS/Linux 启动脚本对接 WebCodex

## 适用场景

- 用网页版 Gemini 直接读写本地代码库并跑构建测试
- 在 AI Studio 聊天中同时聚合多个本地 MCP 服务器
- 想免去手动复制粘贴的多轮 coding agent 循环

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Turn your Google AI Studio and Gemini Web subscription into a hands-free local AI coding agent with zero API-billin
> L23: **MCP SuperAssistant G** is a community-enhanced Chrome extension (based on MCP SuperAssistant v0.7.3) that plugs a
> L110: Browser extensions cannot launch local `stdio` processes and connect to one active MCP endpoint at a time. To run 

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 117 --> 1241
    line [210, 225, 309, 493, 617, 718, 760, 790, 817, 845, 892, 909, 945, 966, 981, 998, 1017, 1037, 1047, 1062, 1075, 1084, 1089, 1126, 1137, 1148, 1148]
```

2026-12-04 210 → 2027-01-02 1,148（+938）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d8b54dabb516` · [字段定义](../../DATASET.md)*
