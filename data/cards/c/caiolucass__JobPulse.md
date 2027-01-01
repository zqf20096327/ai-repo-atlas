# caiolucass/JobPulse

⭐ 5 · JavaScript · 推送 2026-12-31 · [GitHub](https://github.com/caiolucass/JobPulse) · [官网](https://www.jobpulse.com.br) · 个人维护

**求职者聚合职位、匹配简历并生成岗位定制 PDF 简历的应用**

面向求职者的自托管/Web 应用：聚合 Gupy、Jobicy、Himalayas 及 Greenhouse、Lever、Ashby 招聘页的职位，逐条要求比对用户基础简历并标出差距，基于已有事实生成岗位定制 PDF 简历，通过通知和邮件提醒新职位；应用在投递前停止，由用户完成最终提交。默认路径（career-ops）按规则本地计算、不依赖 API key；可选接入外部 AI 助手。提供只读 MCP 服务器供个人 agent 连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按职位逐项要求比对简历，标出已有/可突出/缺失项
- 基于基础简历事实生成职位定制 PDF 简历，不编造经历
- 内置只读 MCP 服务器，可被个人 agent 连接
- 职位评分与差距分析在设备端按规则计算，无需 IA、无成本

## 适用场景

- 集中搜索和管理多个招聘网站的职位
- 为每个岗位生成对应的定制简历
- 订阅新职位通知和邮件摘要

## 场景标签

 · 领域:求职/职业工具

## 证据(README 行号)

> L6: O JobPulse ajuda você a procurar emprego sem se perder no meio de tantas vagas. Ele reúne vagas, mostra o quanto cad
> L52: 1. **Usar o career-ops — sem chave (padrão):** os mesmos botões em cada vaga — analisar, gerar o currículo e prepar
> L93:  da candidatura são calculados no próprio aparelho, por regras, sem IA e sem

## 星数曲线

```mermaid
xychart-beta
    title "caiolucass/JobPulse 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-01 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `32734757ffb7` · [字段定义](../../DATASET.md)*
