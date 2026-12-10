# boromat/polanon

⭐ 43 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/boromat/polanon) · [官网](https://boromat.pl/polanon/) · 个人维护

**面向 LLM 调用与 RAG 的可逆 PII 掩码库，波兰语优先**

在提示离开本机前对个人数据做可逆掩码：PESEL、NIP、IBAN 等波兰标识符经校验和验证后替换为稳定 token（如 <OSOBA_1>），模型答案返回时（含流式传输）将原文还原。核心仅依赖 Python 标准库；可选 spaCy NER、FastPDN、Ollama 二级判官与 Haystack 3 组件。提供 Python 库、CLI 及 OpenAI/Anthropic API 兼容网关（Docker 镜像），让 Claude Code、n8n、Open WebUI 等工具无需改代码即可使用。波兰语特性包括七种语法格的人名识别与 spaCy persName 标签适配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 波兰标识符校验和验证（PESEL/NIP/REGON/IBAN/银行卡），非纯模式匹配
- 波兰人名七种语法格识别，核心无需语言模型
- 稳定 token 的流式还原（跨分片的 token 重组）
- OpenAI/Anthropic API 兼容网关，工具无需改代码接入

## 适用场景

- 把含波兰个人数据的提示发送给 LLM 前自动脱敏、答案流式还原
- 为 Claude Code、n8n、Open WebUI 等现有工具前置网关做全量掩码
- 处理波兰发票与合同文本中的标识符与人名
- 带工具调用的对话中统一映射脱敏历史与工具结果

## 场景标签

 · 领域:LLM 基础设施/数据隐私

## 证据(README 行号)

> L9: **Reversible PII masking for LLM calls, Polish-first.** Mask personal data before a prompt leaves
> L178: `openai_chat.py` does the same for any OpenAI-compatible endpoint (OpenAI, OpenRouter, Azure, vLLM,
> L111: |Components for Haystack 3 pipelines|`pip install "polanon[haystack]"`|

## 星数曲线

```mermaid
xychart-beta
    title "boromat/polanon 星数(近 13 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 22 --> 46
    line [24, 26, 29, 35, 37, 38, 40, 41, 42, 43, 44, 43, 43]
```

2026-11-13 24 → 2026-12-10 43（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `10ac8ebdbf4e` · [字段定义](../../DATASET.md)*
