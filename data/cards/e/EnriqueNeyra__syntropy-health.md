# EnriqueNeyra/syntropy-health

⭐ 19 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/EnriqueNeyra/syntropy-health) · [官网](https://health.syntropylabs.io/) · 个人维护

**自托管个人健康记录：聚合各来源医疗与健康数据于本机**

自托管的个人健康记录应用，将美国患者门户（MyChart/Epic、Oracle Health、athenahealth、eClinicalWorks 约 2,700 家机构）、Apple Health、Oura、WHOOP、Garmin 数据汇聚到自己的电脑上；支持 FHIR/C-CDA 文件、PDF/照片化验单与 DICOM 影像导入，提供多年化验指标图表、家庭成员记录、FHIR/CSV 导出与 CT/MRI/X 光查看。AI 为可选功能：通过 Ollama、LM Studio、自有 API key 或 MCP 接入，只能查询不能修改记录。提供 Mac/Windows 安装包、iPhone 应用、Linux/Docker 部署，许可 AGPL-3.0，处于 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 连接约 2,700 家 Epic/Oracle Health 机构及 athenahealth、eClinicalWorks 门户
- 支持 FHIR/C-CDA 文件、PDF/照片化验单与 DICOM 影像
- 通过 Ollama、LM Studio、API key 或 MCP 接入 AI 问答，可只读查询记录
- 数据库加密、密码保护，数据不经第三方

## 适用场景

- 把各医院患者门户和穿戴设备数据集中到自己的电脑管理
- 多年化验指标可视化并打印就诊摘要
- 在本机用本地模型询问自己的健康记录
- 为家庭成员分别维护记录并控制可见性

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L29: - **AI:** models on your computer with Ollama or LM Studio, your own API key, or apps like Claude and Cursor throug
> L37:  can't change anything. Everything else works without AI.

## 星数曲线

```mermaid
xychart-beta
    title "EnriqueNeyra/syntropy-health 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 16, 17, 18, 19, 19]
```

2026-12-14 13 → 2026-12-27 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d5bb2a6acaca` · [字段定义](../../DATASET.md)*
