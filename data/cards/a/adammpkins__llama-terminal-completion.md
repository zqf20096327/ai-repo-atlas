# adammpkins/llama-terminal-completion

⭐ 194 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/adammpkins/llama-terminal-completion) · [官网](https://adammpkins.github.io/llamaterm/) · 个人维护

**终端 AI 助手：接入任意 OpenAI 兼容 API 完成问答与命令生成**

单二进制 Go 编写的终端 AI 助手，通过 OpenAI 兼容 API 接入 Ollama、LM Studio、OpenAI 等提供商。提供 ask/cmd/chat/agent 等约 40 个子命令：问答、shell 命令生成、代码解释、多步工具调用 agent（含文件读写、undo 回滚）、RAG 索引、语音转录、后台任务等。默认配合本地 Ollama 开箱即用，配置支持 YAML/环境变量/CLI 标志三层覆盖。提供 Windows/macOS/Linux 预编译二进制，也可用 Go 1.25+ 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容任意 OpenAI-compatible API，默认连本地 Ollama 无需 API key
- 多步 agent 循环：工具调用、MCP 服务器、仓库地图、按回合 undo 回滚
- RAG 索引、结构化输出、图像输入、会话与项目记忆持久化
- 命令确认、危险命令检测与 agent 审计日志

## 适用场景

- 在终端里用自然语言生成和执行 shell 命令
- 配合本地 Ollama 离线使用 LLM 助手
- 让 agent 多步完成文件修改类任务并可回滚
- 为 git 提交、脚本流水线接入无人值守的 agent 运行

## 场景标签

`AI 助手` `编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L5: **AI assistant in your terminal** — works with any OpenAI-compatible API.
> L15: - 🔌 **Universal** — Works with Ollama, LM Studio, OpenAI, and more
> L129: ## Supported Providers

## 星数曲线

```mermaid
xychart-beta
    title "adammpkins/llama-terminal-completion 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-31"]
    y-axis "stars" 192 --> 195
    line [193, 194, 194]
```

2026-12-02 193 → 2026-12-31 194（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ceae129b173c` · [字段定义](../../DATASET.md)*
