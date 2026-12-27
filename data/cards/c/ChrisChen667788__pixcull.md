# ChrisChen667788/pixcull

⭐ 139 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ChrisChen667788/pixcull) · [官网](https://github.com/ChrisChen667788/pixcull) · 个人维护 · 中文 README

**面向职业摄影师的本地优先 AI 选片工具，给出评分与理由**

PixCull 在本机完成 RAW 解码、六轴评分（技术/主体/构图/光线/瞬间/美感）、人脸聚类与 GPS 聚类，将照片分为保留/待定/淘汰，并为每帧生成可向客户解释的文字理由与引用摄影经典的建议。以 PyPI 包发布 Python 应用，通过 XMP sidecar 与 Lightroom、Capture One 衔接，支持联机拍摄监听、连拍峰值排序、主动学习队列与 iOS 伴侣应用（需自行用 Xcode 构建）。可选 DeepSeek 云端评审使用用户自己的 API token，照片不离开磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六轴评分且每轴附简短理由，支持 10 个题材纵向预设
- InsightFace ArcFace 嵌入 + DBSCAN 的本地人脸跨批次库
- XMP/IPTC/HTML 画廊导出，Lightroom 与 Capture One 原生读取
- 主动学习队列：根据用户修正调整轴权重与个人风格

## 适用场景

- 婚礼/活动摄影师在不上传客户照片的前提下批量选片
- 向客户解释每张照片的取舍理由并留审计痕迹
- 联机拍摄时对每张新照片实时给出保留/淘汰判断
- 视频素材按同一六轴加时间轴评分并按镜头边界切分候选

## 场景标签

 · 领域:摄影/创意工具

## 证据(README 行号)

> L98: - **Local-first.** RAW decode, scoring, faces, GPS — everything runs
> L130: 1. **6-axis rubric scoring.** Technical, subject, composition, light,
> L153: 4. **Local face clustering.** InsightFace ArcFace embeddings →

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/pixcull 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 134 --> 146
    line [142, 143, 144, 145, 135, 136, 137, 139, 139]
```

2026-11-28 142 → 2026-12-27 139（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dd75a9825c54` · [字段定义](../../DATASET.md)*
