# JurisForce/jurisforce-precedentes-vinculantes

⭐ 4 · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/JurisForce/jurisforce-precedentes-vinculantes) · [官网](https://jurisforce.com.br) · 组织维护

**面向法律研究与 RAG 的巴西司法判例与 súmula 结构化数据集**

JurisForce 维护的巴西约束性判例数据集，收录 68 个法院的 17,268 条 súmula、约束性 súmula、普遍影响议题、重复性上诉、IRDR、IAC 与 OJ，每条记录含 tese 或法律问题。数据按 7 个 jsonl.gz 文件组织，清洗时移除 57 条无实质内容的元数据记录，并规范化废止状态与法院分类。提供 DuckDB 查询示例，数据许可为 CC BY-NC 4.0，示例代码为 MIT，可服务法律研究与法律 RAG 检索。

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

- 17,268 条记录覆盖 68 个法院，每条含 tese 或法律问题
- 清洗后的数据集：移除无内容记录、审计废止状态、修正法院分类
- 提供 DuckDB 直接查询示例（read_json_auto）
- 数据 CC BY-NC 4.0，示例代码 MIT

## 适用场景

- 为法律检索或 RAG 应用准备结构化判例语料
- 按法院与类型统计巴西判例分布（jurimetria）
- 查找 STF/STJ 等法院的约束性 súmula 与普遍影响议题

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L9:  17.268 súmulas, súmulas vinculantes, temas de repercussão geral, recursos repetitivos, IRDRs, IACs e OJs de 68 trib
> L15: Recorte curado do Acervo Jurídico Brasileiro pronto para pesquisa imediata e RAG jurídico:
> L49: - **Licença dos dados:** Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0). Ao reutilizar, 

## 星数曲线

```mermaid
xychart-beta
    title "JurisForce/jurisforce-precedentes-vinculantes 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `6ea7aa6fae94` · [字段定义](../../DATASET.md)*
