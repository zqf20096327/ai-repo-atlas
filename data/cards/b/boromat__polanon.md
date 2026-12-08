# boromat/polanon

⭐ 43 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/boromat/polanon) · [官网](https://boromat.pl/polanon/) · 个人维护

**波兰语优先的可逆 PII 脱敏库与网关，保护发往 LLM 的数据**

在提示离开本地网络前对个人数据进行掩码，模型只看到稳定 token（如 <OSOBA_1>），对模型答案（含流式输出）还原原文。波兰语优先：PESEL/NIP/REGON/IBAN/银行卡号带校验位验证，波兰语姓名覆盖七个语法格且核心不依赖语言模型，仅标准库实现。可选 spaCy NER、Ollama 二级判官、Haystack 3 组件，另提供 OpenAI/Anthropic 兼容的 Docker 网关，供 Claude Code、n8n、Open WebUI 等工具无改动接入。MIT 许可。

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

- 校验位验证的波兰标识符掩码（PESEL/NIP/REGON/IBAN/支付卡）
- 波兰语姓名七格识别，核心仅用标准库
- 流式答案中的 token 还原（StreamRestorer）
- Docker 网关兼容 OpenAI/Anthropic API，工具无需改代码

## 适用场景

- 发提示给 LLM 前掩码波兰语个人数据，回答再还原
- 为 Claude Code、Open WebUI 等工具前置脱敏网关
- GDPR 场景下 RAG 数据进入模型前脱敏
- 对含 tool 调用的完整对话轮做统一映射的掩码与还原

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: **Reversible PII masking for LLM calls, Polish-first.** Mask personal data before a prompt leaves
> L17: **Without writing code**, with the gateway in Docker. Claude Code, n8n, Open WebUI, LibreChat,
> L41: pip install polanon

## 星数曲线

```mermaid
xychart-beta
    title "boromat/polanon 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-08"]
    y-axis "stars" 22 --> 46
    line [24, 26, 29, 35, 37, 38, 40, 41, 42, 43, 44, 44]
```

2026-11-13 24 → 2026-12-08 44（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1a38de7f663a` · [字段定义](../../DATASET.md)*
