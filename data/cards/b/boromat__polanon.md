# boromat/polanon

⭐ 43 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/boromat/polanon) · [官网](https://boromat.pl/polanon/) · 个人维护

**波兰语优先的可逆 PII 掩码库：LLM 调用前脱敏、回答流式还原**

在 prompt 离开本机前把个人数据替换为稳定 token（如 <OSOBA_1>），映射留在本地，模型的回答在流式传输中即可还原为原文。核心仅用 Python 标准库，可选 spaCy NER、FastPDN 与本地/远程 judge 模型增强人名地名识别；针对波兰语场景提供 PESEL/NIP/REGON/IBAN 校验和验证与七种语法格人名识别。提供 Python 库、CLI、Haystack 3 组件及 OpenAI 兼容网关（Docker 镜像），使 Claude Code、n8n、Open WebUI 等工具无需改代码即可接入。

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

- PESEL、NIP、REGON、IBAN、支付卡校验和验证，非法号码拒绝掩码
- 波兰语人名七种语法格与变格姓氏识别，规则路径无需语言模型
- 稳定 token 的流式还原，跨分片 token 可拼接
- OpenAI/Anthropic 兼容网关与带工具调用的整轮 mask_messages

## 适用场景

- 向 Claude/GPT/本地模型发送波兰语含个人数据的文本前先脱敏
- 给 Claude Code、n8n、LibreChat 等已有工具套一层网关掩码
- RAG 流水线中用 Haystack 组件做匿名化与还原
- 处理含 PESEL/IBAN 的波兰语发票与合同文本

## 场景标签

 · 领域:LLM 基础设施/隐私安全

## 证据(README 行号)

> L9: **Reversible PII masking for LLM calls, Polish-first.** Mask personal data before a prompt leaves
> L17: **Without writing code**, with the gateway in Docker. Claude Code, n8n, Open WebUI, LibreChat,
> L41: pip install polanon

## 星数曲线

```mermaid
xychart-beta
    title "boromat/polanon 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03"]
    y-axis "stars" 23 --> 44
    line [24, 26, 29, 35, 37, 38, 40, 41, 42, 43, 43]
```

2026-11-13 24 → 2026-12-03 43（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `de3f59bd3c76` · [字段定义](../../DATASET.md)*
