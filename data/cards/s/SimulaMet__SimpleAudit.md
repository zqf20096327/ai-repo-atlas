# SimulaMet/SimpleAudit

⭐ 35 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/SimulaMet/SimpleAudit) · 组织维护

**本地优先的 AI 系统安全审计与红队对抗测试框架**

SimpleAudit 是由 Simula/SimulaMet 与挪威卫生局合作开发的轻量级 AI 安全审计框架，通过对抗性探测对 AI 系统做多语言审计与红队测试。支持本地运行的开源模型（无需 API），也可选对 API 托管模型做评估；默认不收集或传输用户数据。机制上提供跨模型场景包实验、多次重复判定的稳定性分析（熵/序数离散度/fragile 标记）、自适应重跑、裁判重校验（换裁判、改提示、转录扰动）等检查。以 Python 库形式提供，配套 SimpleAudit Studio 网页界面与在线 demo。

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

- 通过对抗性探测对 AI 系统做多语言安全审计与红队测试
- 支持本地开源模型运行，默认不收集或传输用户数据
- 稳定性分析：多次重复判定并输出熵、序数离散度与 fragile 标记
- 裁判鲁棒性检查：提示重采样、换裁判对比、转录扰动变体

## 适用场景

- 对本地部署的开源模型做安全红队测试
- 跨多个模型运行同一场景包并比较审计结果
- 评估 LLM 裁判判定的稳定性与对提示措辞的敏感度

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L9: **Lightweight AI Safety Auditing Framework**
> L13: SimpleAudit is a simple, extensible, local-first framework for multilingual auditing and red-teaming of AI systems 

## 星数曲线

```mermaid
xychart-beta
    title "SimulaMet/SimpleAudit 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2027-01-01"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-12-02 34 → 2027-01-01 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0ccfc45b92d7` · [字段定义](../../DATASET.md)*
