# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 1,089 · TypeScript · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护 · 中文 README

**把 Gemini Web / AI Studio 订阅接入本地项目的 Chrome MCP 扩展**

基于 MCP SuperAssistant v0.7.3 的社区增强分支，以 Chrome 扩展形式把已有的 Gemini Web / Google AI Studio 订阅接入本地工程：扩展注入聊天页提供 MCP 按钮，经本地代理桥接 stdio/SSE，支持多配置文件的网络 MCP 服务器与 Bearer Token 认证；针对 Gemini 优化多轮工具调用循环（并发与 >60s 调用批处理、历史回放阻断、跨聊天结果隔离），内置 Compact 指令与可选 RTK 输出压缩；提供免构建 .zip 安装与 WebCodex 各 OS 启动脚本。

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

- 免构建 .zip 安装，兼容任意标准 MCP 服务器
- 针对 Gemini/AI Studio 的多轮工具调用循环（批量慢调用、阻断历史回放、聊天隔离）
- WebCodex 启动脚本（Windows/macOS/Linux）将本地项目暴露为 MCP 工具
- Compact 指令与可选 RTK 终端输出压缩

## 适用场景

- 用已有 Gemini 订阅在本地项目跑读码、改文件、构建测试的循环
- 在 Gemini 网页聊天里同时聚合多个本地 stdio MCP 服务器
- 给本地 MCP 服务器配置 Bearer Token 并按配置文件切换

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: **MCP SuperAssistant G** is a community-enhanced Chrome extension (based on MCP SuperAssistant v0.7.3) that plugs a
> L27: 3. **Zero-build `.zip` install that works with any MCP server.** Extract the `.zip` and load it in Chrome with no G
> L125: WebCodex (v0.5.0 tested on Windows and compatible with v0.5.1; v0.5.1 tested on macOS and Ubuntu 24.04 x86_64) exp

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 33 --> 1185
    line [129, 157, 210, 225, 309, 493, 617, 718, 760, 790, 817, 845, 892, 909, 945, 966, 981, 998, 1017, 1037, 1047, 1062, 1075, 1084, 1089, 1089]
```

2026-12-02 129 → 2026-12-29 1,089（+960）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `13aef8fef808` · [字段定义](../../DATASET.md)*
