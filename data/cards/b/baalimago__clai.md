# baalimago/clai

⭐ 153 · Go · MIT · 推送 2026-12-02 · [GitHub](https://github.com/baalimago/clai) · 个人维护

**终端用户的命令行 AI 代理工具，接入多模型**

clai 是一个 unix 风格的命令行 agentic harness：通过 curl 脚本、go install 或 Nix flake 安装，支持 shell 上下文注入系统提示、会话导入、Agent Skills、配置 Profile、模型动词回退（strong/fast/cheap 依次尝试）、-loop 循环直到 -check 通过、结构化 JSON 输出、MCP 服务器接入、双向图像、云同步配置与对话等。数据以管道方式进出，遵循 unix 哲学。支持 OpenRouter、Ollama、Mistral、OpenAI、DeepSeek、Gemini、Anthropic 等供应商，通过环境变量配置 API key。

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

- 模型动词回退机制：strong/fast/cheap 解析为各机器自有的有序模型列表
- -loop 配合 -check 实现迭代至验证通过
- MCP 客户端支持与 Agent Skills 导入
- 支持文本与图像双向、结构化 JSON 输出、云同步配置

## 适用场景

- 在终端里以管道方式向 LLM 提问并处理数据
- 跨机器同步 clai 配置与对话记录
- 用固定问题集对管道输入的数据做多供应商决策判断

## 场景标签

 · 领域:开发者工具/命令行 AI

## 证据(README 行号)

> L10:  <code>clai</code> ( /klaɪ/ , like "cli" in " cli mate") is a unix-like command line agentic harness with batteries
> L49: - **Shell context injection** - Inject shell context into the system prompt via configurable templates.

## 星数曲线

```mermaid
xychart-beta
    title "baalimago/clai 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-05"]
    y-axis "stars" 147 --> 154
    line [151, 148, 152, 153, 153]
```

2026-11-02 151 → 2026-12-05 153（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `954e032baec1` · [字段定义](../../DATASET.md)*
