# hermes-labs-ai/little-canary

⭐ 49 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/hermes-labs-ai/little-canary) · [官网](https://littlecanary.ai) · 组织维护

**为 AI agent 筛查不可信文本中的提示注入风险**

在文本进入 agent 上下文前进行安全筛查的工具：先用已知模式（正则/结构过滤器）检查输入，可选通过本地 Ollama 模型让无工具无凭证的金丝雀模型复现请求，并分析其回复是否被诱导。提供 SecurityPipeline Python 接口、CLI 批量筛查（JSONL）与 HTTP 服务，默认裁决为 advisory（建议性），由宿主决定是否执行拦截。支持 Claude Code、Gemini CLI、OpenAI Agents SDK 等多种宿主集成。README 明确声明无法确立检出率，且存在已记录的漏检案例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模式匹配 + 无工具金丝雀模型的双重筛查机制
- 通过 Ollama 运行本地模型，无需 API key
- 提供 Python 接口、CLI 批量筛查与 HTTP 服务三种使用方式
- 可插拔集成 Claude Code、Gemini CLI、OpenAI Agents SDK 等宿主

## 适用场景

- 筛查检索到的网页片段后再喂给 agent
- 为 agent 工具调用前的输入做安全门禁
- 批量检查 JSONL 数据中是否含注入指令

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Check untrusted text for prompt injection before your agent reads it.**
> L74: ## Put it in front of your agent
> L80: |**Claude Code**|Plugin|Can deny a submitted prompt through the hook|

## 星数曲线

```mermaid
xychart-beta
    title "hermes-labs-ai/little-canary 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2027-01-01 49 → 2027-01-02 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `867ed13869ac` · [字段定义](../../DATASET.md)*
