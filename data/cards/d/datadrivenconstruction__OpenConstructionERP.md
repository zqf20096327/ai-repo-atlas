# datadrivenconstruction/OpenConstructionERP

⭐ 1,660 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionERP) · [官网](https://openconstructionerp.com) · 组织维护

**面向造价与施工团队的开源建筑 ERP：BOQ、算量与 5D 成本建模**

自托管的开源建筑 ERP，围绕一个开放核心提供 240+ 可插拔模块，覆盖工程量清单（BOQ）编辑、IFC/Revit/DWG/PDF 算量、4D 进度计划、5D 成本与招投标。内置 120,000+ 条来自 9 个成本数据库的定价条目，覆盖 40+ 市场；UI 支持 45 种语言和 DIN 276、NRM、MasterFormat 等 30+ 区域标准。AI 部分通过接入外部 LLM 提供商实现智能估价与 PDF 算量。AGPL-3.0 许可，无按席位收费，数据保留在自有服务器上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 IFC/Revit 模型与 DWG/PDF 图纸提取工程量，数量与来源构件关联
- 120,000+ 定价条目、9 个成本数据库，覆盖 40+ 市场含中国、土耳其、巴西等
- 模块化插件架构：可自建、修改或移除任意模块而不影响核心
- 接入多家 LLM 提供商实现文本/照片/PDF 到 BOQ 的 AI 估价

## 适用场景

- 从 PDF 或 BIM 模型算量并直接生成带总价的工程量清单
- 按 DIN 276 / NRM / MasterFormat 规则校验估价质量
- 自托管管理多币种项目组合的预算、财务与招投标

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: **The open-source construction ERP.** BOQ, BIM and CAD takeoff, 4D scheduling, 5D cost and tendering in one self-hos
> L130: |**AI-powered**|Connect any LLM provider (Anthropic, OpenAI, Gemini, Mistral, Groq, DeepSeek) for smart estimation

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionERP 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1401 --> 1683
    line [1424, 1437, 1454, 1464, 1469, 1474, 1479, 1483, 1498, 1501, 1508, 1514, 1521, 1529, 1541, 1561, 1568, 1574, 1583, 1599, 1616, 1632, 1637, 1640, 1645, 1660]
```

2026-11-17 1,424 → 2026-12-16 1,660（+236）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f6616a14e581` · [字段定义](../../DATASET.md)*
