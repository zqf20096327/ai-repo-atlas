# AtlasFO/Atlas-Community

⭐ 93 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/AtlasFO/Atlas-Community) · [官网](https://www.dfir-systems.de) · 个人维护

**面向 DFIR 取证人员的自主调查 agent，输入证据输出报告**

Atlas 是一个数字取证与事件响应（DFIR）agent：接受磁盘镜像、内存转储或日志导出，自主运行磁盘分诊、内存取证、Windows 工件解析、IOC 富化、YARA 狩猎与时间线构建等阶段，返回结构化报告与可点击的审计轨迹，每个发现链接到产生它的工具调用。五类模型角色分工，含对抗性审查角色；报告支持英文/德文，输出 Markdown/HTML/PDF。需 Python 3.11+，支持 Ubuntu 24.04/Debian 12，许可证为 PolyForm Noncommercial 或 Free Trial。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自主运行端到端 DFIR 调查，阶段间无需逐步确认
- 五类模型角色分工，含对结论的对抗性审查
- 每个发现链接到产生它的工具调用，覆盖率台账记录未分析内容
- 支持任意 OpenAI 兼容后端、Anthropic Messages API 与 Telekom LLM Hub

## 适用场景

- 对磁盘镜像或内存转储运行自动化取证分诊
- 事件响应中构建时间线并富化 IOC 指标
- 用 YARA 规则狩猎恶意样本并生成响应计划
- 在仪表盘中追溯每个发现背后的证据链

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An autonomous DFIR agent. Point it at the evidence and get back an investigation that shows its work.
> L20: Atlas is a Digital Forensics and Incident Response (DFIR) agent. Point it at disk images, memory dumps or log expor
> L42: - **Investigates end to end.** Triage, collection, analysis and report run as phases, with no prompt for confirmati

## 星数曲线

```mermaid
xychart-beta
    title "AtlasFO/Atlas-Community 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 133
    line [4, 118, 120, 121, 122, 120, 121, 122, 89, 91, 93, 93]
```

2026-11-06 4 → 2026-12-06 93（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9c889354c8bc` · [字段定义](../../DATASET.md)*
