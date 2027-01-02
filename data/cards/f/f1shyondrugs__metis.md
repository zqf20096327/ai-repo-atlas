# f1shyondrugs/metis

⭐ 18 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/f1shyondrugs/metis) · [官网](https://metis.f1shy312.com) · 个人维护

**自托管的 AI Agent 私有工作台：整合工具、记忆与 MCP**

以 Next.js/TypeScript 构建的自托管应用，将对话作为持久工作区承载 Agent 运行时、上下文、工具与生成文件。提供流式响应与工具调用、MCP 网关（发现并调用本地/远程 MCP 服务器）、带认证的持久浏览器控制、远程设备命令执行，以及工作区（计划、画布、笔记、记忆、终端）。通过安装脚本分发 SHA-256 校验包，接入多家托管与本地模型后端，凭据静态加密。README 提示不要将默认安装暴露公网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 运行时：流式、工具调用、thinking 块、取消与恢复、持久历史
- MCP 网关从单一端点发现、注册并调用本地/远程 MCP 服务器
- 带标签页、表单、点击、输入与截图的持久认证浏览器会话
- 支持托管、本地与 Agent CLI 多类 Provider，凭据加密存储

## 适用场景

- 在自己的机器上私有运行 AI Agent 工作区
- 统一接入多个模型后端并管理 API 凭据
- 通过 MCP 网关挂载自有工具与自动化工作流
- 让 Agent 在受控浏览器会话中操作网页

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### A private, extensible workspace for AI agents. Self-hosted, with any model, built on MCP.
> L23: - **MCP gateway** - discover, register and call local or remote MCP servers from one endpoint
> L25: - **Any provider** - OpenAI, Anthropic, Google, xAI, OpenRouter, Ollama, Codex, Claude Code and any OpenAI-compatib

## 星数曲线

```mermaid
xychart-beta
    title "f1shyondrugs/metis 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 19
    line [11, 14, 15, 16, 17, 18, 18]
```

2026-12-10 11 → 2027-01-02 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `140786a653c3` · [字段定义](../../DATASET.md)*
