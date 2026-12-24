# superdoc/docx-corpus

⭐ 73 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/superdoc/docx-corpus) · [官网](https://docxcorp.us) · 组织维护

**面向开发者/研究者的 500 万+ 公开网页 docx 文档分类语料库**

由 SuperDoc 构建的开放语料：从公开网络收集 500 万+ 真实 Word 文档，提供分类元数据、提取文本、Hugging Face 数据集与下载 API。无密钥时按 IP 限每日 100 次下载请求；免费密钥 30 天内可下载 100,000 个文件。配套 METHODOLOGY.md 说明来源、校验、文本提取与分类方法，taxonomy.json 定义类别，并附带采集与检查文件的流水线（RUNNING.md）供本地运行。数据许可为 ODC-BY 1.0，代码 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 500 万+ 来自公开网页的真实 docx 文档，附分类与提取文本
- API、元数据与 Hugging Face 数据集开放，密钥免费申请
- 附带本地可运行的采集/校验/文本提取流水线
- 提供 takedown 机制，可通过邮件删除文件并从下一版数据集移除

## 适用场景

- 为文档转换/渲染工具建立测试基准语料
- 为 NLP 与基础模型训练流水线提供英文文本数据
- 为 computer-use agent 任务提供文档场景数据源

## 场景标签

 · 领域:数据集/NLP 资源

## 证据(README 行号)

> L5:  5M+ real Word documents from the public web, free to download.
> L38: METHODOLOGY.md says where the files come from, how they are checked, how text is extracted, how categories are assi

## 星数曲线

```mermaid
xychart-beta
    title "superdoc/docx-corpus 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-24"]
    y-axis "stars" 70 --> 74
    line [71, 72, 73, 71, 72, 73, 73]
```

2026-11-25 71 → 2026-12-24 73（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cc4adc426b21` · [字段定义](../../DATASET.md)*
