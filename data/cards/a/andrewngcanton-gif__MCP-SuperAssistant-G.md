# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 617 · TypeScript · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护 · 中文 README

**把 Gemini 网页版与 AI Studio 接入本地 MCP 工具的 Chrome 扩展**

基于原版 MCP SuperAssistant v0.7.3 的社区增强 Chrome 扩展，通过 MCP 协议把 Google AI Studio 与 Gemini 网页版订阅连接到本地项目：读码/搜码、编辑文件、运行终端命令，并自动完成多轮工具调用闭环。内置 Compact 精简工具说明、可选 RTK 压缩冗长命令输出，适配 WebCodex 桌面端，提供 Windows/macOS 一键启动脚本。免构建 .zip 安装，需 Node.js 启动本地 Proxy；暂不支持 Linux 与 Firefox。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多轮工具调用自动闭环：合批并发调用、拦截历史回放、跨会话隔离
- Compact 精简工具说明与可选 RTK 输出压缩以控制上下文占用
- 深度适配 WebCodex（v0.5.0/v0.5.1），提供 Windows/macOS 一键接入脚本
- 免构建 .zip 安装，兼容任意标准 MCP 服务器

## 适用场景

- 用已有的 Gemini 网页版订阅驱动本地编程助手，不额外购买 API
- 让网页端 AI 直接读写本地项目文件并运行构建与测试
- 同时管理多个 MCP 服务器的工具接入与自动执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **MCP SuperAssistant G** 是一款社区增强版 Chrome 扩展（基于 原版 MCP SuperAssistant v0.7.3），把已有的大模型订阅直接接到本地项目上。三条核心价值：
> L23: 1. **零 API 账单焦虑，直连顶级长上下文模型。** 复用 Google AI Studio 免费额度，或直接使用你已订阅的 Gemini 网页版额度，无需另行购买 API。内置 **Compact** 精简工具说明控制上下
> L25: 3. **零构建 `.zip` 安装，兼容任意 MCP 服务器。** 解压 `.zip` 后在 Chrome 直接加载，无需 Git 或 pnpm 源码构建；内置 Windows / macOS 一键启动脚本打通 WebCodex

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 93 --> 529
    line [129, 157, 210, 225, 309, 493, 493]
```

2026-12-02 129 → 2026-12-08 493（+364）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `df2dd206325f` · [字段定义](../../DATASET.md)*
