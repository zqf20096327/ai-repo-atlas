# vahapogut/claude-add-model

⭐ 6 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/vahapogut/claude-add-model) · 个人维护 · 中文 README

**本地网关让 Claude Desktop/Code 使用自选的第三方模型**

运行在本机的桌面网关应用：把 Claude Desktop 与 Claude Code 模型选择器中的请求翻译为目标提供商的 API 格式并转发，支持 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses 与 Google Gemini 四种格式，36 个提供商预设。通过官方第三方推理设置与文档化的兼容网关 API 配置客户端，不修改客户端本体。提供模型管理、连接测试、最多三个跨提供商的回退模型、图像描述代答、Web 搜索代理、请求检查、用量与成本估算。安装包覆盖 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个提供商预设与四种 API 格式（Anthropic/OpenAI/Responses/Gemini）
- 最多三个回退模型的失败重试与转移机制
- 为不支持图像的模型自动生成文字描述；Web 搜索代理到可搜索的模型
- 请求检查器、每日用量统计与成本估算，数据仅存本机

## 适用场景

- 在 Claude Desktop/Code 中接入 Ollama、LM Studio 等本地模型
- 一个模型失效时自动切换到备用提供商继续工作
- 统计每个模型每日的 token 用量并估算花费

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A local gateway for Windows, macOS, and Linux that connects Claude's model pickers to hosted and local providers.
> L22: Use your own providers and models from **Claude Desktop's and Claude Code's model pickers**. Model Bridge runs a ga
> L24: It uses Claude Desktop's official third-party inference setting and Claude Code's documented Anthropic-compatible g

## 星数曲线

```mermaid
xychart-beta
    title "vahapogut/claude-add-model 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-21 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `09dc7e740b29` · [字段定义](../../DATASET.md)*
