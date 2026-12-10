# SimulaMet/SimpleAudit

⭐ 35 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/SimulaMet/SimpleAudit) · 组织维护

**对 AI 系统做对抗性红队审计与安全评分的本地框架**

Simula/SimulaMet 与挪威卫生局合作的 AI 安全审计框架，通过对抗性探测对模型做多语言审计与红队测试，支持本地开源模型（无需 API），也可选调用 API 托管模型做评估。内置实验机制：跨模型场景包对比、多次重复测判定稳定性（熵/序数离散度）、仅对脆弱场景的自适应重跑，以及对已存对话记录的裁判鲁棒性检查（换提示词、换裁判、转录扰动、重判）。经 PyPI 安装，另提供 SimpleAudit Studio 网页界面与在线演示。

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

- 本地优先运行开源模型，默认不收集或传输用户数据
- 重复审计的稳定性分析：熵、序数离散度与 fragile 标记
- adaptive_reruns 仅对脆弱场景追加重跑，可断点续跑
- 裁判鲁棒性检查：PromptVariant、换裁判重判与转录扰动变体

## 适用场景

- 上线前对自建 AI 系统做红队安全审计
- 跨多个模型运行同一场景包并比较审计结果
- 检验 LLM 裁判打分是否随措辞/裁判模型漂移

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L9: **Lightweight AI Safety Auditing Framework**
> L13: SimpleAudit is a simple, extensible, local-first framework for multilingual auditing and red-teaming of AI systems 

## 星数曲线

```mermaid
xychart-beta
    title "SimulaMet/SimpleAudit 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-10"]
    y-axis "stars" 30 --> 36
    line [31, 32, 33, 34, 35, 35]
```

2026-11-11 31 → 2026-12-10 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `66111d47e9aa` · [字段定义](../../DATASET.md)*
