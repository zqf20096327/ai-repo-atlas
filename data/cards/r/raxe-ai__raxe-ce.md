# raxe-ai/raxe-ce

⭐ 121 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/raxe-ai/raxe-ce) · [官网](https://raxe.ai) · 组织维护

**本地运行的 LLM 提示词与 AI Agent 安全扫描器**

RAXE Community Edition 是一个发布在 PyPI 的 Python 扫描器，用于扫描 LLM 提示词、响应和 Agent 工具调用中的提示注入、越狱和工具攻击。检测分两层：L1 为内置的 514 条规则（P95 <5ms），L2 为设备端 5 头神经网络集成（约 40ms）。默认记录发现而不阻断，可通过 on_threat="block" 配置阻断；提示词完全本地扫描，免费版会上传匿名元数据（规则 ID、耗时、提示词哈希）。专有许可，免费使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 514 条检测规则覆盖提示注入、越狱、编码攻击等 14 类威胁
- 设备端 5 头神经网络集成（L2）检测规则未覆盖的攻击
- LangChain/LiteLLM 等框架集成包（raxe[langchain] 等附加安装）
- Agent 场景检测：目标劫持、记忆投毒、工具链校验、多 Agent 交接扫描

## 适用场景

- 在 Agent 处理用户输入前扫描提示注入与越狱攻击
- 将威胁检测结果流式接入 Splunk/Sentinel 等 SIEM
- 对延迟敏感的应用用后台扫描模式异步检测威胁
- 对照 OWASP Agentic Top 10 检查 Agent 应用防护

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L28: RAXE Community Edition is a **Python scanner for LLM prompts, responses and agent tool calls**. It looks for signs 
> L101: ## Integrations
> L103: RAXE integrates with leading agent frameworks and LLM providers:

## 星数曲线

```mermaid
xychart-beta
    title "raxe-ai/raxe-ce 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 120 --> 122
    line [121, 121]
```

2026-12-04 121 → 2027-01-02 121（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cba1bf15a2ee` · [字段定义](../../DATASET.md)*
