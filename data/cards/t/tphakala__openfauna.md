# tphakala/openfauna

⭐ 10 · Go · CC-BY-SA-4.0 · 推送 2026-12-12 · [GitHub](https://github.com/tphakala/openfauna) · 个人维护

**为生物声学模型提供物种元数据与多语言翻译字典**

面向全球生物声学与环境监测社区维护的物种元数据库：以学名为键，组织 30+ 语言的俗名翻译、分类层级（纲/目/科）、分类重命名别名映射，以及 iNaturalist/Wikipedia/Wikimedia 等外部链接与图片引用。数据以按语言拆分的稀疏 JSON 存储，配套 Go 编译器将源数据编译为 translations.csv、metadata.jsonl 与带 schema_version 的 manifest.json 供应用流式摄取；附带校验脚本与 GBIF/iNaturalist/Wikidata 数据抓取工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-SA-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 语言俗名翻译与分类别名（alias）自动继承机制
- Go 编译器生成 CSV/JSONL/manifest 工件，CI 校验工件同步
- 数据引用外部源用稳定 id + URL 模板，新增源为纯数据变更
- 覆盖 BirdNET V2.4/V3.0/V3.0+、Perch V2、BattyBirdNET 等模型的标签翻译

## 适用场景

- 为 BirdNET 等声学检测应用做界面本地化展示
- 消费应用中规范化被重分类的物种学名
- 以编译工件快速填充物种数据库

## 场景标签

 · 领域:生态/生物声学数据

## 证据(README 行号)

> L3: **OpenFauna** is a universal species metadata and translation dictionary built for the global bioacoustics and envir
> L17: - **`data/locales/`**: Discrete JSON files mapping scientific names to translated common names. Managing thousands 

## 星数曲线

```mermaid
xychart-beta
    title "tphakala/openfauna 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-14", "2026-12-26"]
    y-axis "stars" 6 --> 11
    line [7, 10, 10]
```

2026-10-18 7 → 2026-12-26 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `91d8f504b7bb` · [字段定义](../../DATASET.md)*
