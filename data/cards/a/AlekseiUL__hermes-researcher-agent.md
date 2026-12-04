# AlekseiUL/hermes-researcher-agent

⭐ 73 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/AlekseiUL/hermes-researcher-agent) · [官网](https://t.me/Sprut_AI) · 个人维护

**面向研究者的隐私安全 Hermes 研究代理配置：产出证据分级决策简报**

为 Hermes Agent 打包的研究者配置发行：覆盖公开来源检索、GitHub/Reddit/YouTube 采集、文档转 Markdown 摄入、来源谱系去重与反例搜索，输出含结论、证据、解释、警示与下一步的决策简报。内置 evidence gate 与 research-run/v1 可复现产物校验，默认不触碰私有数据、cookie 或凭据；Python 助手脚本可独立运行，安装无需 API key，模型提供方由用户自行配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- evidence gate：检查来源质量、新鲜度、警示与下一步动作
- 来源谱系检查：同一公告的镜像转载只计一条证据线
- 反例门槛：决策相关断言须寻找相反证据或记录覆盖缺口
- 文档摄入技能：PDF/DOCX/PPTX/XLSX/EPUB 等转 Markdown

## 适用场景

- 对工具、厂商、仓库或公开说法做证据分级对比研究
- 判断某 GitHub 仓库是真有采用还是只有 star
- 把公开文档批量转成 Markdown 后做带引用的分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: A privacy-safe Hermes Agent profile for public-source research, document ingestion, source scouting, evidence gradin
> L11: This repository packages a clean researcher profile for Hermes Agent. It is built for people who need an AI researc
> L38: - **Evidence gate** — every serious answer checks source quality, freshness, caveats, and next move.

## 星数曲线

```mermaid
xychart-beta
    title "AlekseiUL/hermes-researcher-agent 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-28", "2026-12-04"]
    y-axis "stars" 62 --> 74
    line [63, 64, 63, 66, 70, 71, 72, 73]
```

2026-11-01 63 → 2026-12-04 73（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5ea397df8259` · [字段定义](../../DATASET.md)*
