# DataFog/datafog-python

⭐ 84 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/DataFog/datafog-python) · [官网](https://datafog.ai) · 组织维护

**面向 AI agent 与 LLM 应用的离线 PII 检测与脱敏库**

DataFog 是一个 Python 库，用于检测与脱敏个人可识别信息（PII）：默认正则引擎做结构化 PII 识别，可选 spaCy/GLiNER NER 引擎处理非结构化文本，内置德语地区实体集。针对 AI 场景提供两个拦截点：Claude Code hook 拦截 agent 工具调用，LiteLLM guardrail 在网关处脱敏请求与响应。全程零网络调用，核心安装仅一个依赖；提供 CLI 与向后兼容 API。OCR 与 Spark 功能已声明弃用，5.0 将移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线 PII 防火墙：Claude Code hook 与 LiteLLM 网关 guardrail 两个现成拦截点
- 正则引擎默认高精度实体集（EMAIL/PHONE/CREDIT_CARD/SSN），凭证类实体（JWT、API_KEY 等）为原生引擎新增
- 可选 spaCy/GLiNER NER 与德语地区实体，allowlist 支持精确值与正则豁免
- 原生 Rust 引擎 + 纯 Python 回退，遥测默认关闭

## 适用场景

- 在 prompt 发给 LLM 前扫描并脱敏其中的 PII
- 为 Claude Code agent 的工具调用加 PII 拦截钩子
- 在 LiteLLM 网关层统一脱敏各 provider 的请求与响应
- 对文本批量做结构化 PII 检测与匿名化

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: DataFog is a Python library for detecting and redacting personally identifiable information (PII).
> L8: - An offline PII firewall for AI agents: a Claude Code hook and a LiteLLM
> L16: DataFog includes two ready-made enforcement points that catch PII at the

## 星数曲线

```mermaid
xychart-beta
    title "DataFog/datafog-python 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 78 --> 85
    line [80, 79, 80, 81, 82, 83, 84, 84]
```

2026-11-27 80 → 2026-12-26 84（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fa64181a291d` · [字段定义](../../DATASET.md)*
