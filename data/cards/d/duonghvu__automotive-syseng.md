# duonghvu/automotive-syseng

⭐ 11 · MIT · 推送 2026-04-21 · [GitHub](https://github.com/duonghvu/automotive-syseng) · 个人维护

**为汽车系统工程师提供需求/安全/合规分析的 AI 技能**

以 SKILL.md 系统提示形式分发的汽车系统工程技术：提供 8 种分析模式，包括 INCOSE 规则评分与 EARS 模式合规检查、MISRA-C:2012 静态审查、SAE J3016 ADAS 等级分类、ISO 26262 HARA/ASIL 判定、AUTOSAR 架构审查、ISO 21448 SOTIF 分析等。通过 git clone 安装至 Claude Code 技能目录，或将 SKILL.md 内容粘贴为 ChatGPT Custom GPT、Cursor 等任意接受系统提示的 AI 工具的提示词。声明非认证工具，不能替代认证静态分析器与安全评估流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 种分析模式覆盖需求、编码、安全、架构到 ADAS 分级
- 基于 INCOSE GfWR 42 条规则与 EARS 16 种问题类型的需求评分
- 编码 ISO 26262/21448/21434、SAE J3016、MISRA-C:2012、AUTOSAR 等公开标准知识
- git clone 即可安装至 Claude Code，或以系统提示方式用于任意 AI 工具

## 适用场景

- 用 EARS/INCOSE 规则为系统需求打分并定位问题
- 对 C 代码做 MISRA-C:2012 规则的早期静态审查
- 评估驾驶自动化系统对应的 SAE L0-L5 等级
- 进行 ISO 26262 HARA 与 ASIL 判定的前期分析

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Version 1.0** — A comprehensive AI-powered analysis skill for automotive safety-critical systems engineering. Work
> L123: Initial public release. Includes 8 analysis modes, 8 reference files, and follows the Claude Code skill authoring 

## 星数曲线

```mermaid
xychart-beta
    title "duonghvu/automotive-syseng 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-04 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5f1bb0044d6c` · [字段定义](../../DATASET.md)*
