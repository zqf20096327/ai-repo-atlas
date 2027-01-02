# ChrisChen667788/pixcull

⭐ 140 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ChrisChen667788/pixcull) · [官网](https://github.com/ChrisChen667788/pixcull) · 个人维护 · 中文 README

**为职业摄影师提供本地优先的 AI 选片与交付核对工具**

面向摄影师的本地优先 AI 选片工具：对整组照片做 6 轴评分（技术/主体/构图/光线/瞬间/美学）并给出保留建议，支持相似帧比对、连拍峰值排序、InsightFace 人脸聚类与 GPS 位置聚类；可将评级导出为 XMP sidecar 供 Lightroom / Capture One 使用，交付前按客户确认清单核对成品文件夹。评分默认本地运行（--vlm-mode off），配 MiniMax key 可上传云端评判。macOS/Linux 上需 Python 3.11–3.13，安装与部分模型需初始下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 6 轴评分规则与 10 个题材垂直方向的阈值调整
- InsightFace 人脸聚类跨拍摄识别同一人物
- XMP/IPTC 导出兼容 Lightroom 与 Capture One，含连拍 tether 模式
- 交付前按确认/取消文件名清单核对成品

## 适用场景

- 婚礼/活动拍摄当天上千张照片的快速筛选
- 不能上传 SaaS 服务的保密稿件本地选片
- 多机位素材按人脸 ID 合并整理
- 交付前核对客户确认与取消的文件清单

## 场景标签

`人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L13:  AI photo culling and delivery checks for photographers
> L165: 1. **6-axis rubric scoring.** Technical, subject, composition, light,
> L188: 4. **Local face clustering.** InsightFace ArcFace embeddings →

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/pixcull 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-25", "2027-01-02"]
    y-axis "stars" 134 --> 146
    line [143, 144, 145, 135, 136, 137, 139, 139]
```

2026-12-04 143 → 2027-01-02 139（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8df02d1d3d17` · [字段定义](../../DATASET.md)*
