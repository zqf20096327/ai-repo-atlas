# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 760 · TypeScript · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护 · 中文 README

**Chrome 扩展：把 Gemini 网页版与 AI Studio 接入本地 MCP 工具编程闭环**

基于原版 MCP SuperAssistant v0.7.3 的社区增强分支 Chrome 扩展，将 Google AI Studio 与 Gemini 网页版订阅连接到本地项目：自动完成多轮读取代码、编辑文件、运行构建测试并回传结果的工具调用闭环。提供 WebCodex 适配（本地文件/终端 MCP 工具）、RTK 输出压缩、Compact 精简工具说明、自动执行/自动发送、双语界面与分层超时机制。通过 GitHub Releases 提供 .zip 免构建安装，实测支持 Windows 11 与 macOS Chrome，暂不支持 Linux 与 Firefox。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 复用 Gemini 网页版/AI Studio 订阅额度，无需另行购买 API
- 多轮工具调用自动闭环：并发合批、慢工具等待、历史回放拦截
- WebCodex 深度适配与 Windows/macOS 一键启动脚本，兼容任意 MCP 服务器
- Compact 精简指令与可选 RTK 压缩冗长命令输出

## 适用场景

- 用已有的 Gemini 订阅在网页端读写本地代码项目
- 让网页 AI 自动跑构建与测试并回传结果
- 通过本地 Proxy 汇总多个 MCP 服务器接入浏览器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **MCP SuperAssistant G** 是一款社区增强版 Chrome 扩展（基于 原版 MCP SuperAssistant v0.7.3），把已有的大模型订阅直接接到本地项目上。三条核心价值：
> L23: 1. **零 API 账单焦虑，直连顶级长上下文模型。** 复用 Google AI Studio 免费额度，或直接使用你已订阅的 Gemini 网页版额度，无需另行购买 API。内置 **Compact** 精简工具说明控制上下
> L74: WebCodex（Windows 实测 v0.5.0 并兼容 v0.5.1，macOS 实测 v0.5.1）可以把你电脑上的代码目录打包成"读文件 / 搜代码 / 跑终端命令"等 MCP 工具，让网页里的 Gemini 或 AI 

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 66 --> 823
    line [129, 157, 210, 225, 309, 493, 617, 718, 760]
```

2026-12-02 129 → 2026-12-12 760（+631）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `834f34bb7316` · [字段定义](../../DATASET.md)*
