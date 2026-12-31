# ChrisChen667788/pixcull

⭐ 139 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ChrisChen667788/pixcull) · [官网](https://github.com/ChrisChen667788/pixcull) · 个人维护 · 中文 README

**面向摄影师的本地优先 AI 挑图与交付核对工具**

PixCull 是一款本地优先的照片挑选（culling）与交付核对应用：对成组照片做 6 轴评分（技术/主体/构图/光线/瞬间/美学）、按题材切换阈值、支持本地文件夹分组比片与同步 1:1 缩放；生成带引用的建议清单（优点/缺点/建议），并可将评分与色标导出为 XMP sidecar 供 Lightroom 与 Capture One 使用。提供 InsightFace 人脸聚类、GPS 聚类、连拍峰值排序、成品文件夹独立核对等功能。macOS/Linux 上以 Python 3.11–3.13 运行，Studio 走本地服务无需云 API key；云端评分需 MiniMax key 与用户同意。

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

- 6 轴评分规则栈，每轴 1–5 星并附理由
- XMP/IPTC 导出兼容 Lightroom 与 Capture One，含 tether 实时判定
- InsightFace ArcFace 人脸聚类与跨批次人脸库
- 本地与云端评分可选（--vlm-mode off / MiniMax key）

## 适用场景

- 婚礼/活动摄影师从上千张照片中快速选出目标数量成片
- 交付前核对成品文件夹是否漏掉客户确认的文件、混入已取消的文件
- 在 Lightroom/Capture One 联机拍摄时实时给出保留/待定/剔除判定

## 场景标签

 · 领域:摄影/媒体工作流工具

## 证据(README 行号)

> L13:  AI photo culling and delivery checks for photographers
> L140: - **Choose where judging happens.** For local scoring, use `pixcull run /path/to/shoot --vlm-mode off`. With a Min
> L163: 1. **6-axis rubric scoring.** Technical, subject, composition, light,

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/pixcull 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-31"]
    y-axis "stars" 134 --> 146
    line [143, 144, 145, 135, 136, 137, 139, 139]
```

2026-12-02 143 → 2026-12-31 139（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `395c7e60c5ee` · [字段定义](../../DATASET.md)*
