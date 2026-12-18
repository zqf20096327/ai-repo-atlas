# ChrisChen667788/pixcull

⭐ 135 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ChrisChen667788/pixcull) · [官网](https://github.com/ChrisChen667788/pixcull) · 个人维护 · 中文 README

**面向职业摄影师的本地 AI 选片工具：打分并给出理由**

在本地机器上运行的摄影选片（culling）工具：将照片分为保留/待定/淘汰，按技术、主体、构图、光线、瞬间、美学六轴打分并给出可读的理由与建议。强调本地优先——RAW 文件不上传，可选 DeepSeek 云评审使用用户自己的 API token。输出 XMP sidecar 供 Lightroom 与 Capture One 原生读取，支持 IPTC 说明、HTML 画廊、本地人脸聚类、GPS 聚类、连拍峰值排序、iOS 配套应用与视频选片。MIT 许可，Python 实现，PyPI 分发。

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

- 六轴评分体系，每轴 1–5 星并附理由与引典建议
- 本地运行：RAW 解码、评分、人脸、GPS 均在本地执行，照片不上传
- InsightFace ArcFace 嵌入 + DBSCAN 跨批次人脸库
- XMP sidecar 导出，Lightroom 与 Capture One 原生识别

## 适用场景

- 婚礼/活动摄影师批量选片且需向客户解释淘汰理由
- 受 NDA 或 IP 合同约束不能上传客户照片的场景
- 连拍同一场景自动挑选峰值帧并保留前后帧
- 通过修正反馈学习个人选片偏好（主动学习队列）

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L28:  PixCull sorts a shoot into keep, maybe and cull, scores every frame on six
> L78: - **Local-first.** RAW decode, scoring, faces, GPS — everything runs
> L110: 1. **6-axis rubric scoring.** Technical, subject, composition, light,

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/pixcull 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 134 --> 146
    line [135, 136, 137, 138, 140, 142, 143, 144, 145, 135, 135]
```

2026-11-19 135 → 2026-12-18 135（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fb1f378dfd10` · [字段定义](../../DATASET.md)*
