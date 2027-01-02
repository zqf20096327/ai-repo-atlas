# jellydn/tiny-coding-agent

⭐ 15 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/jellydn/tiny-coding-agent) · 个人维护

**给开发者的轻量 TypeScript 编码 Agent CLI**

以 TypeScript 构建的终端编码 Agent，提供 Ink 终端 UI、文件操作/bash/grep/glob/网页搜索内置工具、MCP 客户端集成、记忆系统、可复用 Agent Skills、插件与生命周期 Hook 机制，并支持 JSON 输出供工具链调用。通过 login 命令交互式接入 LLM 提供商，API key 存于本地配置或环境变量。危险工具执行前需确认，可用 --allow-all 跳过以用于 CI。安装支持 macOS/Linux 一行脚本、Homebrew 或 bun 源码构建；要求 macOS 11+/Linux glibc 2.28+，x64/arm64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI、Anthropic、Ollama、OpenRouter、OpenCode、ChatGPT 登录等多种 LLM 接入方式
- 内置 MCP 客户端与默认 context7、serena 服务器
- SKILL.md 格式的 Agent Skills 与自定义插件系统
- 危险工具执行前确认机制与 JSON 输出模式

## 适用场景

- 在终端里让 AI 完成改 bug、写函数等编码任务
- 接入本地 Ollama 模型做离线/免费编码辅助
- 通过 MCP 扩展文档查询与语义代码操作
- 在 CI 中以 --allow-all 与 --json 集成自动化流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A lightweight, extensible coding agent built in TypeScript that helps developers with coding tasks across TypeScript
> L14: - **MCP Client Integration**: Connect to Model Context Protocol servers for extended capabilities
> L13: - **Multi-Provider LLM Support**: Works with OpenAI, ChatGPT Plus/Pro (Sign in with ChatGPT), Anthropic, Ollama, Op

## 星数曲线

```mermaid
xychart-beta
    title "jellydn/tiny-coding-agent 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `6b839168233c` · [字段定义](../../DATASET.md)*
