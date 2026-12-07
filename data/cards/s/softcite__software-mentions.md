# softcite/software-mentions

⭐ 85 · JavaScript · Apache-2.0 · 推送 2026-11-18 · [GitHub](https://github.com/softcite/software-mentions) · 组织维护

**从学术文献 PDF/XML 中识别软件提及与引用的服务**

GROBID 模块形式的服务，识别学术文本、出版商 XML 和 PDF 中的软件提及，并将软件引用与参考文献区匹配消歧（CrossRef/Unpaywall），可结合 Wikidata 做实体链接，并分类每条提及是使用、创建还是公开共享。模型可选 CRF（Wapiti）或深度学习（BiLSTM-CRF、ELMo、SciBERT/LinkBERT，经 DeLFT）。官方推荐以约 8-11GB 的 Docker 镜像运行，默认端口 8060 并提供控制台演示页与 Python 客户端；源码构建需 JDK 及配套安装 GROBID、DeLFT、Pub2TEI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 识别学术 PDF/XML 中的软件提及并输出 PDF 坐标（bounding box）
- 支持 CRF 与深度学习模型（BiLSTM-CRF、ELMo、SciBERT/LinkBERT）可选组合
- 软件提及与参考文献识别、CrossRef/Unpaywall 消歧及 Wikidata 实体链接联动
- 区分软件的使用/创建/公开共享属性并提供文档级汇总

## 适用场景

- 批量挖掘科研论文中的软件提及用于研究软件计量
- 监测科研产出中的开源科学与数据/软件共享情况
- 生成带软件标注的可交互增强 PDF

## 场景标签

`科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: The goal of this GROBID module is to recognize any software mentions in scholar textual documents, publisher XML and
> L29: As the other GROBID models, the module relies only on state-of-the-art machine learning. The tool can use linear CR

## 星数曲线

```mermaid
xychart-beta
    title "softcite/software-mentions 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-04", "2026-12-07"]
    y-axis "stars" 83 --> 86
    line [85, 84, 85, 85]
```

2026-11-07 85 → 2026-12-07 85（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5f9f5a452356` · [字段定义](../../DATASET.md)*
