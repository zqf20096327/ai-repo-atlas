# oubeyd123/photo_search

⭐ 11 · Python · 推送 2026-06-06 · [GitHub](https://github.com/oubeyd123/photo_search) · 个人维护

**本地隐私照片库的自然语言/人脸图像搜索桌面应用**

Electron + FastAPI 构建的本地照片搜索应用：用 CLIP ViT-B/32 实现文字描述与参考图搜图，用 InsightFace buffalo_l 实现人脸检索，向量存于本地 Qdrant。全部在本地运行，无云端依赖。安装需 Python 3.10/3.11 与 Node 18+，首次运行自动从 HuggingFace 下载约 850MB 模型；GPU 可选，可加速索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述搜图（CLIP ViT-B/32）
- 参考图片相似搜索与人脸识别搜索（InsightFace buffalo_l）
- 100% 本地运行，照片不离开本机
- 首次建索引后仅增量处理新照片

## 适用场景

- 在私人照片库里用一句话找到目标照片
- 上传人脸照片找出某人出现的所有照片
- 不想把照片上传云端做搜索

## 场景标签

`语义搜索` `人脸识别` · 领域:知识与检索

## 证据(README 行号)

> L1: # 📸 PhotoSearch — AI-Powered Local Photo Search
> L25: |Image Search|CLIP ViT-B/32 (SentenceTransformers)|
> L26: |Face Search|InsightFace · buffalo_l model|

## 星数曲线

```mermaid
xychart-beta
    title "oubeyd123/photo_search 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-21 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `19b6ca7816cc` · [字段定义](../../DATASET.md)*
