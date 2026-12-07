# google-marketing-solutions/vigenair

⭐ 248 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/google-marketing-solutions/vigenair) · 组织维护

**面向广告主的生成式 AI 长视频广告改片工具**

基于 GCP 多模态生成式模型的解决方案，将长视频广告自动转制为多格式、面向不同受众的短变体，生成视频、图像与文本素材用于 Demand Gen 与 YouTube 广告。用户在 Angular Web 应用中按片段剪辑、拖拽排序、生成变体并按 ABCD 目标评分。部署依赖 Google 账号、GCP 项目及多个 IAM 角色，通过 Cloud Shell 中 npm start 部署 Cloud Function 与 Apps Script UI，可用 Terraform 部署后端。README 声明非 Google 官方产品。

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

- 自动将长视频广告转制为多种格式与受众的短变体
- 生成视频、图像与 Demand Gen 文本素材（含多语言）
- 按 ABCD 目标对变体进行评估、评分与改进建议
- 支持 .mov 自动转 .mp4、3:4/4:3 比例与智能取景

## 适用场景

- 把长视频广告快速产出竖版/方形等多格式短变体
- 为 Demand Gen 和 YouTube 广告批量生成图像与文本素材
- 对生成的视频变体做 ABCD 合规评估与打分

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L75: **ViGenAiR** *(pronounced vision-air)* harnesses the power of multimodal Generative AI models on Google Cloud Platf
> L8: **Disclaimer: This is not an official Google product.**

## 星数曲线

```mermaid
xychart-beta
    title "google-marketing-solutions/vigenair 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 240 --> 249
    line [241, 243, 244, 245, 244, 246, 247, 248, 248]
```

2026-11-07 241 → 2026-12-07 248（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `90e1e3741d11` · [字段定义](../../DATASET.md)*
