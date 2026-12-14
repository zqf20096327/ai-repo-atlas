# HuangZC0419/Label-fast

⭐ 731 · Python · 推送 2026-12-10 · [GitHub](https://github.com/HuangZC0419/Label-fast) · 个人维护 · 中文 README

**离线多模态数据标注平台：文本/图像/PDF 与 LLM 语料标注**

可完全离线、自托管的数据标注与分类平台，整合文本 NER 与关系抽取、图像框选与 VQA、多轮问答语料、PDF/OCR 混合标注、国标/航标分类六个模块，由 start.bat 一键拉起 7 个服务（四个后端 + MinerU OCR + OCR Worker + Vue 3 前端）。内置 chinese-roberta-wwm-ext + CRF 的 NER 训练、评估、推理与模型管理，形成标注—训练闭环。面向内网、涉密与断网环境的数据生产团队；依赖 Windows 环境、conda 与本地模型缓存（约数 GB），无 Docker 路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六合一模块：文本/图像/问答/混合/模型/分类统一入口与 JWT 鉴权
- PDF/图片经本地 MinerU OCR 转 Markdown 后标注实体、关系、表格
- RoBERTa-CRF 的 NER 训练、继续训练、评估、推理与多模型切换
- 导出 JSON/JSONL/CSV/Doccano 等多格式，全部资源本地化无云依赖

## 适用场景

- 内网或涉密环境下标注文本 NER 与关系抽取数据
- 构建大模型微调用的多轮问答与 VQA 语料
- PDF/图片文档的版面与实体结构化标注
- 训练中文 NER 模型并直接消费标注结果

## 场景标签

 · 领域:数据标注/NLP 工具

## 证据(README 行号)

> L14: > **Label-Fast（数据标注与分类工具）** 是一套可完全离线运行的**开源数据标注平台**，覆盖
> L61: |模型标注|NER 训练与推理|`chinese-roberta-wwm-ext` + CRF，支持训练、继续训练、评估、模型管理与多模型切换|
> L44: - **模型标注**：文档解析 + 基于 RoBERTa-CRF 的 NER 训练、推理、评估与结果标注。

## 星数曲线

```mermaid
xychart-beta
    title "HuangZC0419/Label-fast 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 692 --> 733
    line [695, 717, 721, 726, 730]
```

2026-12-09 695 → 2026-12-14 730（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `98974753fa3b` · [字段定义](../../DATASET.md)*
