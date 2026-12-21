# boromat/polanon

⭐ 44 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/boromat/polanon) · [官网](https://boromat.pl/polanon/) · 个人维护

**波兰语优先的 LLM 调用可逆 PII 掩码库**

在提示离开本机前掩码个人数据，只让模型看到 <OSOBA_1> 等稳定 token，再在模型回答中还原原文，支持流式还原，映射不出本进程。波兰语特性：PESEL/NIP/REGON/IBAN/银行卡校验和验证、七个语法格的人名识别（规则路径无需语言模型）、适配波兰 spaCy 模型的 persName 标签。核心仅依赖标准库；另提供 Docker 网关，使 OpenAI/Anthropic API 工具无需改代码接入；含 CLI、Haystack 3 组件与 PDF/DOCX/OCR 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 校验和验证的 PESEL/NIP/REGON/IBAN/银行卡掩码
- 波兰语七格人名识别，规则路径无需语言模型
- 稳定 token 与流式回答还原，映射不出进程
- Docker 网关兼容 OpenAI/Anthropic API 的现有工具

## 适用场景

- 波兰语文本送入 LLM 前做 PII 脱敏（GDPR 场景）
- 在 Claude Code/n8n/Open WebUI 等工具前部署掩码网关
- 把模型回答中的 token 还原为真实姓名与号码
- 对 PDF/DOCX 及扫描件生成脱敏副本

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: **Reversible PII masking for LLM calls, Polish-first.** Mask personal data before a prompt leaves
> L17: **Without writing code**, with the gateway in Docker. Claude Code, n8n, Open WebUI, LibreChat,
> L116: |Components for Haystack 3 pipelines|`pip install "polanon[haystack]"`|

## 星数曲线

```mermaid
xychart-beta
    title "boromat/polanon 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-09", "2026-12-17", "2026-12-21"]
    y-axis "stars" 37 --> 45
    line [38, 40, 41, 42, 43, 44, 43, 44, 44]
```

2026-11-22 38 → 2026-12-21 44（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a80dba987137` · [字段定义](../../DATASET.md)*
