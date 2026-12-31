# RishitNegi036/Tech-Fusions

⭐ 3 · Python · 推送 2026-11-22 · [GitHub](https://github.com/RishitNegi036/Tech-Fusions) · [官网](https://techfusion-governance.onrender.com) · 个人维护

**给品牌与内容团队的发布前规范审查平台**

发布前品牌治理与内容审查平台：管理者上传 PDF/TXT 品牌规则手册，创作者输入文案后即时获得违规高亮、通俗解释、一键替换建议与 0–100 规范对齐分数。由 FastAPI 服务与原生 JS 界面组成，包含规则引擎、数值核对、Inkloom ONNX 句子分类、混合 RAG（TF-IDF+MiniLM）与图像筛查（配色、标志区域、alt 文本检查），审批后签发可公开验证的 Trust Certificate。Neo4j 图为派生投影，SQL 为主数据源；22 种印度语言审计依赖 Sarvam AI（可选，默认离线）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则手册上传（≤5 MiB，30 页）并提取术语、语气规则与已批准事实
- Inkloom ONNX 句子分类器（BAD/GOOD/NEEDS_CONTEXT），附带标注集评估结果
- 混合 RAG 结合 TF-IDF 余弦相似度与 MiniLM 密集检索
- 审批签发带签名、可二维码验证的 Trust Certificate，篡改检测输出 TAMPERED

## 适用场景

- 发布营销文案前检查术语、数值与语气是否符合品牌规则手册
- 多工作区的创作者—审核者—管理者协作审批流程
- 审计包含印地语等 22 种印度语言或 Hinglish 混写的文案
- 向公众提供证书 ID/二维码验证发布内容审批记录

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: TechFusion is a pre-publication brand governance platform and real-time **Content Guardian Angel**. A Manager upload
> L87: |Inkloom ML|BAD, GOOD and NEEDS_CONTEXT probabilities for each sentence|An unchanged MiniLM-L6-v2 encoder feeds the
> L88: |Hybrid RAG|Ranked source passages and similarity scores|Combines lexical TF-IDF cosine with dense MiniLM similarit

## 星数曲线

```mermaid
xychart-beta
    title "RishitNegi036/Tech-Fusions 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7878d4d51875` · [字段定义](../../DATASET.md)*
