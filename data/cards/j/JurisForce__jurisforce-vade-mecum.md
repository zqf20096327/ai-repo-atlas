# JurisForce/jurisforce-vade-mecum

⭐ 4 · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/JurisForce/jurisforce-vade-mecum) · [官网](https://jurisforce.com.br) · 组织维护

**按条文结构化编排的巴西联邦法律数据集，供检索/RAG 使用**

该仓库提供 CF/88 宪法及 44 部巴西联邦法律法规的结构化数据，共 11,369 个条文（dispositivos），以 JSON 与 Markdown 两种格式发布。每条法律按条文分节，带 LexML URN、稳定 ID（jfn-）与官方原文链接。仓库每日监测 Planalto 官方文本，逐条检测变更并生成前后对比与实用说明，通过专用 commit 发布，另提供 changelog.jsonl 结构化记录。数据许可为 CC BY-NC 4.0，商业使用需另行申请；示例代码为 MIT。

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

- 45 部联邦法规按条文分段的结构化数据（11,369 条 dispositvos），JSON/MD 双格式
- 每条带 LexML URN、jfn- 稳定 ID 与官方原文链接
- 每日监测官方文本并逐条生成变更前后对比，含 changelog.jsonl
- 收录税制改革 LC 214/2025、EC 132/2023 与新招标法 Lei 14.133/2021

## 适用场景

- 为法律问答系统准备逐条可引用的法规语料
- 构建基于法规条文的 RAG 检索库
- 追踪某部法律条文的修订历史与生效变化
- 做法律计量（jurimetria）研究时直接读取结构化条文

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L9:  CF/88 + 44 códigos e leis federais brasileiras estruturadas por artigo (11.369 dispositivos), prontas para pesquisa
> L15: Em vez de raspar HTML do Planalto ou quebrar leis de 600 mil caracteres em chunks cegos, este repositório entrega a

## 星数曲线

```mermaid
xychart-beta
    title "JurisForce/jurisforce-vade-mecum 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7985dd9f8dad` · [字段定义](../../DATASET.md)*
