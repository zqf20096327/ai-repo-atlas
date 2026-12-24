# JurisForce/jurisforce-tpu-cnj

⭐ 3 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/JurisForce/jurisforce-tpu-cnj) · [官网](https://jurisforce.com.br) · 组织维护

**巴西 CNJ 官方统一诉讼表数据集（4 表 8,844 项，层级化）**

收录巴西国家司法委员会（CNJ）4 张官方统一诉讼表（TPU）：Assuntos、Classes、Movimentos、Documentos，共 8,844 项，按 Resolução CNJ nº 46/2007 整理，重建完整层级树（hierarquia[]），附带官方术语表、适用司法领域（justicas[]）与稳定 ID（jft-）。数据以 JSONL.gz 与 CSV 双格式发布，附 Python/DuckDB 查询示例脚本。数据许可为 CC BY-NC 4.0，商业使用需另行申请；示例代码为 MIT。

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

- 4 张 TPU 表共 8,844 项，含重建的完整层级树
- JSONL.gz + CSV 双格式导出，附 Python/DuckDB 查询示例
- 条目带稳定 ID（jft-）、官方术语表与适用司法领域标注

## 适用场景

- 为 PJe/eproc/e-SAJ/Projudi 等电子诉讼系统的文书分类提供标准表
- 司法计量（jurimetria）研究中引用官方层级分类
- 为法律领域 LLM 应用提供结构化分类数据

## 场景标签

 · 领域:法律/开放数据集

## 证据(README 行号)

> L9:  As 4 Tabelas Processuais Unificadas oficiais do Conselho Nacional de Justiça (8.844 itens: Classes, Assuntos, Movim
> L15: Todo sistema jurídico brasileiro, peticionamento eletrônico (PJe, eproc, e-SAJ, Projudi), classificação de peças e 

## 星数曲线

```mermaid
xychart-beta
    title "JurisForce/jurisforce-tpu-cnj 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `6eacdd706fef` · [字段定义](../../DATASET.md)*
