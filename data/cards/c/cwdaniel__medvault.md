# cwdaniel/medvault

⭐ 54 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/cwdaniel/medvault) · 个人维护

**本地私有医学影像工作站：管理 CT/MRI/X 光并获得 AI 阅片笔记**

面向个人与家庭用户的本地医学影像工作站：导入影像光盘中的 DICOM 文件，在浏览器仪表板中进行 2D/3D 查看，支持 CT、MRI、X 光与透视 cine 循环。AI 部分包括通过 Ollama 运行的 MedGemma 逐序列读图并生成通俗语言摘要，TotalSegmentator 在 CT 上勾画约 117 个器官/骨骼/血管并测量体积，以及读取健康记录（支持 MyChart 导入）并回答问题。附带就诊准备页、疼痛标注图、家庭时间线等功能，多成员账号通过 Keycloak 登录隔离。README 注明 AI 为研究模型，可能漏检或编造，放射科医生报告才是参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MedGemma（经 Ollama 本地运行）逐序列读图并生成通俗语言研究摘要
- TotalSegmentator 勾画约 117 个器官/骨骼/血管，测量体积并生成彩色叠加
- 统一查看器覆盖 CT、MRI、X 光与透视 cine 循环
- 健康记录聚合（MyChart 导入/PDF/照片）与本地 AI 问答

## 适用场景

- 把影像光盘里的 CT/MRI 导入本地统一查看，不再依赖各光盘自带的查看器
- 让本地 AI 生成通俗摘要，帮助理解影像并准备向医生提问
- 集中管理全家的就诊记录、化验报告并按成员登录隔离
- 记录疼痛位置与感受，打印成图表带给医生

## 场景标签

`知识库管理` `文档问答` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L9: - **MedGemma** (through Ollama) reads representative images from every series
> L25: Your scans, your records and the AI stay on your PC. MedVault only contacts the hospitals you connect, and public s

## 星数曲线

```mermaid
xychart-beta
    title "cwdaniel/medvault 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 32 --> 56
    line [34, 35, 36, 38, 54, 54]
```

2026-12-10 34 → 2027-01-02 54（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2cbac95f80f0` · [字段定义](../../DATASET.md)*
