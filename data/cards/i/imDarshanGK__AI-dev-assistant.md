# imDarshanGK/AI-dev-assistant

⭐ 100 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/imDarshanGK/AI-dev-assistant) · [官网](https://qyverixai.onrender.com/app) · 个人维护

**面向开发者的代码理解与 bug 分析助手，规则引擎为主、LLM 可选**

QyverixAI 是一个开源 AI 开发者助手，结合本地规则引擎与可选 LLM 分析，提供代码 bug 与反模式检测、英文解释、堆栈翻译、Fix Lab 浏览器内运行对比、Secret Shield 凭据脱敏、ZIP 项目审查与 CycloneDX SBOM 导出等功能。以 FastAPI 后端加无构建步骤的浏览器前端运行，支持 WebSocket 协作与 VS Code 扩展。默认无需外部 LLM 即可运行，限制包括 Secret Shield 基于模式匹配可能漏检且不检查上传文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则引擎本地运行，默认无需外部 LLM 与 API key
- Secret Shield 在分析前识别并脱敏可能的凭据
- Trace Translator 将堆栈转换为可操作指引
- ZIP 上传的项目审查与 CycloneDX SBOM 导出

## 适用场景

- 在本地分析代码中的 bug 与反模式
- 把堆栈报错转成可执行的修复建议
- 上传项目 ZIP 做依赖审查并导出 SBOM
- 在编辑器中通过 VS Code 扩展调用分析

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L23: QyverixAI is an open-source AI developer assistant for understanding, debugging,
> L24: and improving code. It combines a fast rule-based engine with optional LLM
> L28: service: rule-based analysis works locally, and optional integrations are

## 星数曲线

```mermaid
xychart-beta
    title "imDarshanGK/AI-dev-assistant 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 79 --> 100
    line [81, 80, 83, 84, 86, 87, 89, 90, 93, 94, 96, 98, 99, 99]
```

2026-12-04 81 → 2027-01-02 99（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `6f4482e821db` · [字段定义](../../DATASET.md)*
