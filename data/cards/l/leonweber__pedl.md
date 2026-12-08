# leonweber/pedl

⭐ 11 · Python · 推送 2026-12-01 · [GitHub](https://github.com/leonweber/pedl) · 组织维护

**科研人员从生物医学文献中抽取蛋白质与药物关联的命令行工具**

基于机器阅读模型的文本挖掘框架：借助 PubTatorCentral 检索超 3000 万篇摘要与 400 余万篇全文，预测蛋白质间及药物-蛋白质间的关联类型（如磷酸化调控、复合物、激动剂/抑制剂等），并附文献证据。提供 pedl-extract 提取与 pedl-summarize 汇总两个命令，支持单对、批量、全量及文件列表输入，结果输出 Excel 或 CSV，可按 MeSH 词条过滤与置信度阈值筛选。测试覆盖 Linux/macOS，Windows 仅验证基本功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检索 30M 摘要与 4M+ 全文（经 PubTatorCentral）并预测关联类型
- 支持蛋白质-蛋白质 7 类与药物-蛋白质 12 类关联
- pedl-extract / pedl-summarize 双命令流水线，输出可汇总表格
- 可选 ElasticSearch 索引支持超过 100 对的批量检索

## 适用场景

- 查询某蛋白与另一蛋白在文献中报道的相互作用类型
- 批量筛查药物列表对靶蛋白的调控关系并汇总成表
- 按 MeSH 主题（如淋巴瘤）过滤提取结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: PEDL+ is a powerful framework designed to extract protein-protein and drug-protein associations from biomedical lite
> L27: PEDL+ provides two main commands: `pedl-extract` and `pedl-summarize`. The default workflow consists of using `pedl

## 星数曲线

```mermaid
xychart-beta
    title "leonweber/pedl 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-03 11 → 2026-12-08 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `228798287333` · [字段定义](../../DATASET.md)*
