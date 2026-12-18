# JurisForce/jurisforce-acervo-starter

⭐ 4 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/JurisForce/jurisforce-acervo-starter) · [官网](https://jurisforce.com.br) · 组织维护

**巴西法律数据开放数据的快速入门套件：模式、样本与 RAG 示例**

由 JurisForce 维护的巴西法律数据开放数据（Acervo Jurídico Brasileiro）快速入门套件。它包含覆盖 5 个实体的 JSON Schema 2020-12、大小约 3 MB 的本地测试样本（包含 CF/88、STF 合宪性摘要、STJ 重复性主题等）、三个开箱即用的 Python 脚本（DuckDB 法学统计分析、官方来源锚定的 RAG 字面检索、结构化校验），以及 releases 索引与 Legal Benchmark BR v0.1 规范。样本用于在不下载 28 GiB 完整数据的情况下进行本地测试。数据采用 CC BY-NC 4.0 协议，商业使用需另行申请许可；脚本遵循 MIT 协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个法律实体的 JSON Schemas 2020-12 模式定义
- 包含用于本地测试的 3 MB 样本，无需下载 28 GiB 的完整数据
- 包含 DuckDB 分析、官方来源锚定 RAG 检索及结构化校验脚本
- 包含用于评估法律 LLMs 和 RAG 管道的 Legal Benchmark BR v0.1 规范

## 适用场景

- 在本地测试解析和校验巴西司法决策数据
- 使用 DuckDB 对法律样本进行统计分析
- 基于官方数据构建法律领域的 RAG 检索原型

## 场景标签

`模型评测` `RAG` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L9:  Comece em 60 segundos com o Acervo Jurídico Brasileiro: JSON Schemas 2020-12, amostra leve, exemplos em DuckDB/Pyth
> L15: - **schemas/** — JSON Schemas 2020-12 formais para todas as 5 entidades (`jfp`, `jfe`, `jfa`, `jfn`, `jfd`).
> L22: - **benchmark/** — Especificação v0.1 do **JurisForce Legal Benchmark BR** para avaliar LLMs e pipelines de RAG jur

## 星数曲线

```mermaid
xychart-beta
    title "JurisForce/jurisforce-acervo-starter 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-18 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a1236998fa98` · [字段定义](../../DATASET.md)*
