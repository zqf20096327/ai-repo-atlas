# afernandesvigo/UxIASec

⭐ 6 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/afernandesvigo/UxIASec) · [官网](https://doi.org/10.5281/zenodo.25093402) · 个人维护

**面向 LLM 与 AI 代理安全教学的 19 个漏洞实验靶场平台**

一个故意设计为存在漏洞的教学靶场：提供 19 个动手实验，覆盖 OWASP LLM Top 10 2026 与 Agentic Top 10 2026 全部 20 项风险。每个实验带可切换的漏洞模式与安全模式，内置使用真实 function calling 的助手

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个实验覆盖 OWASP LLM 2026 与 Agentic 2026 全部 20 项风险
- 真实 function calling 助手与可见的 agent trace
- 漏洞/安全双模式切换，教师面板实时查看全班 trace
- JSONL（ECS 风格）日志用于 SOC/SIEM 后续练习

## 适用场景

- 课堂上开展 AI 安全 red teaming 实操练习
- 以 CTF 计分板形式组织班级对抗赛
- 用日志数据做 SOC/SIEM 分析演练

## 场景标签

`网络安全` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: **A deliberately vulnerable target for learning LLM and AI agent security.**
> L8: Nineteen hands-on labs on the **OWASP Top 10 for LLM Applications 2026** and the
> L10: *function calling*, a visible **agent trace**, and a vulnerable mode and a secure mode per lab.
> L93: Nineteen labs on the **OWASP Top 10 for LLM Applications 2026** and the

## 星数曲线

```mermaid
xychart-beta
    title "afernandesvigo/UxIASec 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2027-01-01 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `7c8586e69405` · [字段定义](../../DATASET.md)*
