# objeck/objeck-lang

⭐ 168 · C++ · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/objeck/objeck-lang) · [官网](https://objeck.org) · 个人维护

**内置 Agent/MCP/本地模型支持与 JIT 编译 VM 的编程语言**

Objeck 是面向对象与函数式编程语言，带针对 AMD64/ARM64 的 JIT 编译运行时。语言层面将 Agent、工具、MCP 服务器与本地模型接入作为内置能力：函数经 `@tool` 文档注释声明为 MCP 工具，`obr --mcp` 启动服务器，`AgentScope` 提供步数/令牌预算与取消审批机制。标准库覆盖 HTTP/1.1-3/QUIC、JSON、正则、SQL 查询、机器学习（逻辑回归、CNN）、计算机视觉与 LLM 库（OpenAI/Gemini/Ollama/Anthropic）。提供 .deb/.pkg/.tgz 安装包与在线 Playground（42 个示例）。Alpine/musl 发行版不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 函数经 @tool 文档注释声明即成 MCP 工具，含类型化客户端与 stub 生成
- provider 无关的 Agent 工具循环 API.Agent，支持取消、预算与审批
- 内置机器学习库（CSR 稀疏矩阵、CNN、TF-IDF）与计算机视觉库
- REPL、LSP（VSCode/Sublime/Kate）与 DAP 调试器

## 适用场景

- 把现有函数快速暴露为 MCP 工具供 Claude Code/Claude Desktop 调用
- 无需 API key 通过 Ollama 调用本地模型构建 Agent
- AI/ML 原型验证与计算机视觉实验
- 开发 Web 服务与实时应用

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L43: - 🤖 **Agents built in**: `@tool`/`@resource`/`@prompt` declarations, `obr --mcp` servers, typed MCP clients, budget
> L44: - 🏠 **Local or hosted models**: Ollama (no key), Anthropic, OpenAI, Gemini, ONNX, OpenCV — no third-party packages
> L257:  * **A toolkit for AI agents** &mdash; `API.Agent` is a provider-neutral tool-use loop for Claude, OpenAI, Gemini 

## 星数曲线

```mermaid
xychart-beta
    title "objeck/objeck-lang 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-24"]
    y-axis "stars" 165 --> 169
    line [166, 167, 168, 168]
```

2026-11-25 166 → 2026-12-24 168（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c2c98eb3972f` · [字段定义](../../DATASET.md)*
