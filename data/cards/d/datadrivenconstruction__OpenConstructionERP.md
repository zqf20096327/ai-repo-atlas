# datadrivenconstruction/OpenConstructionERP

⭐ 1,568 · TypeScript · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/datadrivenconstruction/OpenConstructionERP) · [官网](https://openconstructionerp.com) · 组织维护

**给建筑与造价从业者的开源自托管 ERP：算量、BOQ 与 5D 成本建模**

面向建筑工程行业的开源自托管 ERP 平台，覆盖 BOQ 编辑、IFC/Revit/DWG/PDF 算量、4D 进度计划、5D 成本与招投标管理。内置 12 万+条价格项目、覆盖 40+ 市场的 9 个成本库，支持 45 种语言界面与 30+ 地区标准（DIN 276、NRM、MasterFormat、GAEB 等）。AI 部分通过接入任意 LLM 提供商实现智能估算与 PDF 量提取，输出带置信度评分的 BOQ。桌面安装包开箱即用，也可 pip 或 Docker 安装，数据留在自有服务器，AGPL-3.0 许可、无按席位收费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 IFC/Revit 3D 模型与 DWG/PDF 图纸提取工程量并关联到构件
- 接入任意 LLM 提供商（Anthropic、OpenAI、Gemini、Mistral、Groq、DeepSeek）做智能估算
- 120,000+ 成本项目，9 个成本库覆盖 40+ 市场（含中国、土耳其、巴西等）
- 内置 DIN 276、NRM、MasterFormat 规则校验引擎，输出质量评分报告

## 适用场景

- 把模型或图纸的工程量直接算成带价格的清单项
- 在自有服务器上管理项目财务、招投标与 4D 进度
- 从文字、照片、PDF 或表格快速生成初步 BOQ
- 按 DIN/NRM/MasterFormat 规则校验估算文件质量

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: **The open-source construction ERP.** BOQ, BIM and CAD takeoff, 4D scheduling, 5D cost and tendering in one self-hos
> L122: |**AI-powered**|Connect any LLM provider (Anthropic, OpenAI, Gemini, Mistral, Groq, DeepSeek) for smart estimation
> L199:  Drop a drawing, let AI extract the quantities, then push them straight into the BOQ.

## 星数曲线

```mermaid
xychart-beta
    title "datadrivenconstruction/OpenConstructionERP 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 982 --> 1621
    line [1093, 1035, 1314, 1358, 1371, 1387, 1398, 1405, 1409, 1424, 1437, 1454, 1464, 1469, 1474, 1479, 1483, 1498, 1501, 1508, 1514, 1521, 1529, 1541, 1561, 1568]
```

2026-11-02 1,093 → 2026-12-05 1,568（+475）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `04ea399d72ce` · [字段定义](../../DATASET.md)*
