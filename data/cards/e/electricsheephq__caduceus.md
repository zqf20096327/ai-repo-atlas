# electricsheephq/caduceus

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/electricsheephq/caduceus) · 组织维护

**本地保险库中基于个人 DNA 与健康数据生成带引用的健康回答**

Caduceus 是 Hermes Agent 的插件，将用户的 DNA 原始数据（23andMe、AncestryDNA 等五种来源）、Promethease 报告、Apple Health 导出、FHIR R4 健康记录导入本机 SQLite 保险库。用户以自然语言提问时，Agent 调用 caduceus_genome、caduceus_trend 等工具，生成同时引用基因型、体重曲线、化验结果与文献的回答，每部分标注来源与证据等级。搜索、导入与报告在本地运行；带隐私分级、研究追踪（gene–drug 对文献监控）与擦除命令。需 Hermes 0.23.0 以上，无需 API key 与额外依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 DNA、Apple Health、健康记录与研究文献，回答逐条标注来源
- 数据存储于本机 SQLite 保险库，导入与搜索本地运行
- 内置 CPIC 基因–药物核查与 GLP-1 用药伴随指标
- 支持后台导入、断点续传与 /caduceus erase 全量擦除

## 适用场景

- 结合自己的基因与化验数据理解药物反应
- 向医生出示一页健康简报与重建的变异报告
- 追踪与自己基因–药物组合相关的新研究

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: # Caduceus: Personalized Health & DNA AI
> L24: It needs Hermes Agent 0.23.0 or newer and nothing else: no API keys, no extra packages. Restart Hermes, then try th
> L74: - **One answer from all your data:** your genotype, your weight curve, your lab results and published research, eac
> L76: - **Your vault stays on your machine:** search, imports and reports run locally. The agent reads only the slices a 

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/caduceus 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0ebe5e3caf13` · [字段定义](../../DATASET.md)*
