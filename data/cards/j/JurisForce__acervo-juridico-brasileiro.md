# JurisForce/acervo-juridico-brasileiro

⭐ 5 · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/JurisForce/acervo-juridico-brasileiro) · [官网](https://jurisforce.com.br) · 组织维护

**面向法律从业者的巴西法律数据集：4700万判决+120万法规，每日更新**

由 JurisForce 维护的巴西公开法律资料聚合数据集，收录 4700 万条司法判决（存于 GitHub Releases 的 jsonl.gz 文件）、120 万条法规、29,475 条 enunciados 与 17,330 条 qualified precedents。每条记录保留官方来源链接与字面文本，使用稳定的 JurisForce ID 前缀，每日由流水线增量更新。配有数据字典、JSON Schema（2020-12）、覆盖矩阵与 catalog.json 机器可读索引。许可为 CC BY-NC 4.0，商业使用需另行授权；不收录保密案件。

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

- 47,081,287 条二审判决与 1,203,133 条法规，JSON Lines 压缩格式
- 每条记录含官方来源链接、ISO 8601 日期与稳定 ID（jfp-/jfe-/jfd- 等前缀）
- 每日增量更新，按年份/月份分区发布，单文件小于 2GB
- 提供 JSON Schema 验证、SHA-256 索引与 DuckDB/Python/RAG 入门套件

## 适用场景

- 做 jurimetria（司法计量）研究需要大规模判决文本
- 为律所搭建法律检索与研究数据库
- 构建法律领域 RAG 或基准测试的数据源
- 查询各法院对特定法律议题的裁判倾向

## 场景标签

 · 领域:法律/开放数据

## 证据(README 行号)

> L9:  Precedentes, enunciados, legislação e decisões judiciais em um só lugar, com a fonte oficial preservada
> L45: **Retrato do acervo em 13/12/2026** (gerado automaticamente a cada atualização)
> L76: Todos os arquivos são **JSON Lines comprimidos** (`.jsonl.gz`): um registro por linha, em UTF-8.

## 星数曲线

```mermaid
xychart-beta
    title "JurisForce/acervo-juridico-brasileiro 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-14 3 → 2026-12-24 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `edd318336f1e` · [字段定义](../../DATASET.md)*
