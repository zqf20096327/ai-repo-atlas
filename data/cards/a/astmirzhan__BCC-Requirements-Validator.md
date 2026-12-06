# astmirzhan/BCC-Requirements-Validator

⭐ 3 · HTML · MIT · 推送 2026-11-28 · [GitHub](https://github.com/astmirzhan/BCC-Requirements-Validator) · 个人维护

**需求文档审查 AI agent：按 ISO/IEEE 标准出缺陷报告**

一个在开发启动前审查需求文档的 AI agent：读取 PDF/DOCX/Markdown/TXT，拆分出带引文与行号的需求条目，逐条对照 ISO/IEC/IEEE 29148 §5.2.5 九项特性，并检查整体完整性、一致性等，生成俄文 md+html 报告，每条缺陷指向文档具体位置并给出是否可开始开发的结论。默认用 Google Gemini 免费层，支持 Ollama 本地模型与任何 OpenAI 兼容 API；确定性规则引擎先行检查，模型引文须在原文中命中，4 次模型调用并缓存。面向金融科技/银行场景（hackathon 产出）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐条缺陷附带原文引文与行号，未命中的引文移入附录
- 确定性规则引擎（无 LLM）先行检查，结果传给模型避免重复
- Gemini 过载/超限时自动切换 fallback 模型，支持 Ollama 本地运行
- 任何 critical 缺陷强制判定为不启动开发

## 适用场景

- 开发启动前审查需求规格说明书找出矛盾与缺陷
- 银行内网环境用本地模型审查不外传的需求文档
- 复核需求文档的完整性、一致性与可追溯性

## 场景标签

`代码审查` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L5: **An AI agent that reviews a requirements document before development starts and writes a report in Russian.**
> L26: 1. **splits it into requirements**, each with an exact quote and line number;
> L112: - **Deterministic rules** (`validator/rules.py`) catch what a model can miss and never hallucinate. Their findings

## 星数曲线

```mermaid
xychart-beta
    title "astmirzhan/BCC-Requirements-Validator 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3b5dd2fb2254` · [字段定义](../../DATASET.md)*
