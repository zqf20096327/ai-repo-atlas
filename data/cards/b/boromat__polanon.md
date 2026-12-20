# boromat/polanon

⭐ 44 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/boromat/polanon) · [官网](https://boromat.pl/polanon/) · 个人维护

**面向 LLM 调用的可逆波兰语 PII 脱敏库**

在提示词离开本地网络前对个人数据做可逆脱敏：识别文本中的 PESEL/NIP/IBAN 等波兰标识符（带校验位验证）、七种变格的波兰人名等，替换为 <OSOBA_1> 之类的稳定 token，模型回答流式返回时还原原文。核心仅依赖 Python 标准库；可选 spaCy NER、FastPDN 仲裁器与本地 judge 模型增强识别。以 pip 包、CLI 和 OpenAI/Anthropic API 兼容网关（Docker 镜像）形式提供，并附带 Haystack 3 组件。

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

- PESEL/NIP/REGON/IBAN/银行卡等标识符的校验位验证（非仅模式匹配）
- 波兰人名七种语法变格识别，核心路径无需语言模型
- 稳定 token 映射支持流式回答还原，映射不离开本地进程
- 提供 OpenAI/Anthropic API 兼容网关，Claude Code/n8n/Open WebUI 等工具无需改代码

## 适用场景

- 波兰语文本发给 LLM 前自动脱敏、回答返回后自动还原
- 让 Claude Code、n8n、Open WebUI 等工具经网关调用模型时对每条请求脱敏
- Django/Flask/Celery 等后端中对含个人信息文本做匿名化处理
- PDF/DOCX/扫描件等文档的脱敏副本生成（OCR 可选）

## 场景标签

 · 领域:数据隐私/LLM 安全中间件

## 证据(README 行号)

> L9: **Reversible PII masking for LLM calls, Polish-first.** Mask personal data before a prompt leaves
> L17: **Without writing code**, with the gateway in Docker. Claude Code, n8n, Open WebUI, LibreChat,
> L18: Hermes Agent and any other tool that speaks the OpenAI or Anthropic API keep working as they did,

## 星数曲线

```mermaid
xychart-beta
    title "boromat/polanon 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-06", "2026-12-09", "2026-12-17", "2026-12-20"]
    y-axis "stars" 37 --> 45
    line [38, 40, 41, 42, 43, 44, 43, 44, 44]
```

2026-11-21 38 → 2026-12-20 44（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `70dc7aabf0a7` · [字段定义](../../DATASET.md)*
