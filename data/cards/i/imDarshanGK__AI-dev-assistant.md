# imDarshanGK/AI-dev-assistant

⭐ 100 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/imDarshanGK/AI-dev-assistant) · [官网](https://qyverixai.onrender.com/app) · 个人维护

**面向开发者的代码审查工具：找 bug、解释代码、建议修复**

开源开发者助手，提供代码解释、bug 定位（带行号与修复建议）、可读性改进建议、编辑器内密钥泄露警告（Secret Shield）及 ZIP 项目分析（依赖检查、CycloneDX SBOM 导出）。默认引擎为规则实现，无需 AI API key 即可运行；LLM 分析与 AI 聊天为可选项，需用户自备 provider key。含 FastAPI 后端、无构建步骤的 Web 前端与 VS Code 扩展，支持实时协作、历史记录与 Docker 部署。README 注明规则引擎可能漏报，Secret Shield 不检查上传文件。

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

- 规则引擎默认运行，无需 AI key，可选接入 LLM
- bug 报告带行号、英文解释与修复建议
- Secret Shield 在编辑器内警告疑似密钥并脱敏
- ZIP 项目分析与 CycloneDX SBOM 导出

## 适用场景

- 提交前检查代码中的潜在 bug 与安全问题
- 让初学者阅读代码的英文解释与修复建议
- 导出项目依赖的 SBOM 做软件物料清单

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: An open-source developer assistant that explains, debugs and improves your code.
> L6: **No AI key needed.** Connect an LLM only if you want to.
> L93: |**AI chat**|Optional, with your own provider key|
> L104:     B -. optional .-> D[LLM provider]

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `b6007136e4be` · [字段定义](../../DATASET.md)*
