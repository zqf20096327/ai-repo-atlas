# SimulaMet/SimpleAudit

⭐ 35 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/SimulaMet/SimpleAudit) · 组织维护

**面向 AI 系统的本地优先红队审计与对抗探测框架**

由 Simula/SimulaMet 与挪威卫生局合作开发的轻量级 AI 安全审计框架，通过对抗探测对 AI 系统做多语言审计与红队测试，支持本地运行的开源模型，默认不收集或传输用户数据。提供实验管理（跨模型对比同一场景包）、稳定性分析（重复运行与熵/序数离散度判定脆弱场景）、自适应重跑、判官鲁棒性检查（提示变体、换判官、转录扰动）等功能。Python 3.11+，通过 PyPI 安装，另有 SimpleAudit Studio Web 界面与在线演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ModelAuditor 与 AuditExperiment 对多个模型运行同一场景包并对比结果
- 稳定性分析输出熵与序数离散度，标记判官不一致的脆弱场景（低于 60% 一致率）
- reframing_check 支持提示变体、换判官、转录扰动等判官鲁棒性检查
- 提供 SimpleAudit Studio 网页界面与无安装的在线演示

## 适用场景

- 上线前对本地部署的开源模型做安全红队测试
- 在多个模型上运行同一场景包比较审计结果
- 检验 LLM 判官评分在不同提示措辞下是否稳定

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L9: **Lightweight AI Safety Auditing Framework**
> L13: SimpleAudit is a simple, extensible, local-first framework for multilingual auditing and red-teaming of AI systems 

## 星数曲线

```mermaid
xychart-beta
    title "SimulaMet/SimpleAudit 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-27 34 → 2026-12-26 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d4c69b676e03` · [字段定义](../../DATASET.md)*
