# Companion-Inc/feynman

⭐ 10,272 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Companion-Inc/feynman) · [官网](https://feynman.is) · 组织维护

**面向研究者的开源 AI 科研 agent CLI**

Feynman 是一个 CLI 形式的 AI 研究代理：提供 deepresearch、文献综述、论文评审、论文代码审计、复现计划、ML 训练配方、草稿撰写等工作流命令，输出保存到 outputs/ 与 papers/ 目录，部分工作流附带 provenance 来源记录文件。检索源覆盖 alphaXiv、Semantic Scholar、OpenAlex、arXiv、PubMed 等学术数据库及网络与 Hugging Face，可读取本地 PDF；基于 Pi 运行时内置 researcher/verifier/reviewer/writer 四个 agent，可通过 MCP 添加自有工具。遥测可开关。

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

- 10 种科研工作流命令（/deepresearch、/lit、/audit、/replicate 等）
- 检索 alphaXiv、Semantic Scholar、arXiv、PubMed 等 11 类来源并生成 provenance 文件
- 运行于 Pi，含 researcher/verifier/reviewer/writer 四个 agent
- 支持通过 feynman mcp add 接入 Zotero 等自有工具

## 适用场景

- 对某研究主题做带引用核查的深度调研
- 梳理某课题的共识、分歧与开放问题
- 审阅论文草稿并生成修改计划
- 核对论文声明与其公开代码的一致性

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  The open source AI research agent.
> L45: |`/deepresearch <topic>`|Planned investigation with parallel researchers and citation checks|

## 星数曲线

```mermaid
xychart-beta
    title "Companion-Inc/feynman 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10145 --> 10283
    line [10156, 10157, 10158, 10159, 10162, 10166, 10175, 10183, 10194, 10200, 10206, 10221, 10227, 10231, 10236, 10241, 10242, 10251, 10254, 10258, 10260, 10265, 10271, 10272]
```

2026-11-27 10,156 → 2026-12-26 10,272（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-22 · 置信度 high · 依据 README sha `fd4fa325da3a` · [字段定义](../../DATASET.md)*
