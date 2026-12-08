# datadrivenconstruction/OpenConstructionERP

⭐ 1,583 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionERP) · [官网](https://openconstructionerp.com) · 组织维护

**给估算与项目管理者的开源建筑 ERP，覆盖算量与 5D 成本**

自托管的建筑行业 ERP 平台，围绕 BOQ（工程量清单）、BIM/CAD/PDF 算量、4D 进度与 5D 成本建模组织，内置 193 个后端模块与 12 万余条价格项（覆盖 40+ 市场的 9 个成本库）。支持 IFC/Revit/DWG/PDF 输入提取工程量，按 DIN 276、NRM、MasterFormat 等规则校验，导出 GAEB XML/Excel/PDF。AI 功能：接入外部 LLM 供应商生成估算，以及 AI 辅助 PDF 算量。UI 支持 45 种语言。桌面安装包、pip 与 Docker 三种安装途径，无独立数据库依赖。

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

- 从 IFC/Revit/DWG/PDF 提取工程量并关联到构件
- 120,000+ 价格项，9 个成本库覆盖 40+ 市场
- 接入 Anthropic、OpenAI、Gemini、Mistral、Groq、DeepSeek 等 LLM 做估算
- 内置 DIN 276/NRM/MasterFormat 校验规则与质量评分

## 适用场景

- 从图纸或 BIM 模型算量并生成可投标的工程量清单
- 用文本、照片或 PDF 快速生成带置信分数的估算
- 在同一平台做进度计划、成本控制与财务/挣值跟踪

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: **The open-source construction ERP.** BOQ, BIM and CAD takeoff, 4D scheduling, 5D cost and tendering in one self-hos
> L120: |**AI-powered**|Connect any LLM provider (Anthropic, OpenAI, Gemini, Mistral, Groq, DeepSeek) for smart estimation
> L197:  Drop a drawing, let AI extract the quantities, then push them straight into the BOQ.

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionERP 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1288 --> 1609
    line [1314, 1358, 1371, 1387, 1398, 1405, 1409, 1424, 1437, 1454, 1464, 1469, 1474, 1479, 1483, 1498, 1501, 1508, 1514, 1521, 1529, 1541, 1561, 1568, 1574, 1583, 1583]
```

2026-11-08 1,314 → 2026-12-08 1,583（+269）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bf25c3ad8595` · [字段定义](../../DATASET.md)*
