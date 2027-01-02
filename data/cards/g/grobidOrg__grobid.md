# grobidOrg/grobid

⭐ 5,298 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/grobidOrg/grobid) · [官网](https://grobid.readthedocs.io) · 组织维护

**从学术 PDF 中抽取结构化元数据与全文的机器学习库**

GROBID（Generation Of Bibliographic Data）是面向学术与技术出版物的机器学习文档解析库，将原始 PDF 抽取、解析并重组为结构化 XML/TEI 文档。功能覆盖标题区抽取、参考文献解析（CRF 默认模型，可选 Deep Learning 模型提升精度）、引文上下文解析、全文结构化、人名/机构/日期解析、专利参考文献抽取、资助信息与版权识别等，共管理 68 个标签。提供 Web 服务 API、Java API、Docker 镜像、Python/Java/Node.js 批处理客户端及训练评估框架。构建需 OpenJDK 21，Linux/macOS 开箱可用，Deep Learning 模型需通过 JEP 与 DeLFT 启用，GPU 可加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 到 XML/TEI 的结构化抽取，覆盖 68 个细粒度标签
- CRF 为默认模型，可选 RNN/transformers 深度学习模型混合配置
- 提供 Web 服务 API、Java API、Docker 镜像与多语言批量客户端
- 附带训练数据半自动生成与端到端基准评测框架

## 适用场景

- 批量将学术 PDF 解析为结构化书目与全文数据
- 从论文中抽取并合并参考文献元数据（DOI/PMID）
- 构建带 PDF 坐标定位的交互式文献阅读界面
- 在文献规模流水线中做命名实体/物理量等结构化抽取

## 场景标签

`文档解析` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L20: GROBID is a machine learning library for extracting, parsing and re-structuring raw documents such as PDF into stru
> L25: - __References extraction and parsing__ from articles in PDF format, around .87 F1-score against on an independent 
> L46: - **OpenJDK 21** for building GROBID from source

## 星数曲线

```mermaid
xychart-beta
    title "grobidOrg/grobid 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5252 --> 5300
    line [5256, 5257, 5258, 5259, 5261, 5265, 5270, 5274, 5277, 5279, 5282, 5285, 5286, 5287, 5288, 5292, 5296, 5296]
```

2026-12-03 5,256 → 2027-01-02 5,296（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cab612b3d63c` · [字段定义](../../DATASET.md)*
