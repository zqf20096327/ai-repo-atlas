# yoy123/lmstudio-copilot-provider

⭐ 45 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/yoy123/lmstudio-copilot-provider) · [官网](https://github.com/yoy123/lmstudio-copilot-provider#readme) · 个人维护

**VS Code 扩展：让 Copilot Chat 使用本地 LM Studio 模型**

一个 VS Code 扩展，将本机或远程 LM Studio 服务器中的模型接入 Copilot Chat 的模型选择器，支持流式响应、工具调用、终端/文件工具及可选的图像生成。本地场景可自动启动 LM Studio 并懒加载所选模型，无需单独安装 CLI；远程服务器通过 serverUrl 配置，SSH 隧道可用 Treat As Remote 跳过本地 CLI 操作。还提供实验性内联补全、上下文 token 预算管理与 MCP 工具 schema 处理。要求 VS Code 1.104.0 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 LM Studio 模型加入 Copilot Chat 模型选择器并流式输出
- 本地自动启动 LM Studio 与懒加载模型，CLI 随 LM Studio 自带
- 支持远程服务器、SSH 隧道及 OpenAI 兼容服务器（如 Strata）
- 可选 A1111/DALL-E 兼容端点图像生成与实验性内联补全

## 适用场景

- 在 Copilot Chat 中直接调用本机 LM Studio 运行的本地模型
- 通过 SSH 隧道或远程服务器使用部署在专用机器上的 LM Studio
- 为支持的本地模型启用工具调用与终端命令执行

## 场景标签

 · 领域:开发工具/LLM 接入

## 证据(README 行号)

> L3: Run local LM Studio models inside VS Code Copilot Chat with streaming responses, tool calling, and optional image ge
> L14: - Adds LM Studio models to the Copilot Chat model picker
> L46: OpenAI-compatible servers such as Strata are also supported. Set `lmstudio-copilot.serverUrl` to the server's base 

## 星数曲线

```mermaid
xychart-beta
    title "yoy123/lmstudio-copilot-provider 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-19"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-11-20 44 → 2026-12-19 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `75846f25e6e3` · [字段定义](../../DATASET.md)*
