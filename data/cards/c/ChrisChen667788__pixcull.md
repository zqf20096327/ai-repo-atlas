# ChrisChen667788/pixcull

⭐ 140 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ChrisChen667788/pixcull) · [官网](https://github.com/ChrisChen667788/pixcull) · 个人维护 · 中文 README

**给职业摄影师的本机 AI 选片与交付核对工作台**

PixCull 是面向摄影师的本地优先选片与交付核对工具：对照片按技术、主体、构图、光线、瞬间、美学六个轴打分，覆盖风光、人像、野生动物、婚礼等 10 个题材垂直项；支持人脸聚类、连拍排序、相似帧比较、1:1 对焦检查、A/B 同步比片，并可导出 XMP 评分与 IPTC 标注供 Lightroom、Capture One、darktable 使用。默认本地评分可离线运行，接入 MiniMax key 后可启用云端评委并需记录用户同意。视频侧提供时间线、转录剪辑与 EDL 导出；iOS 伴侣应用需用 Xcode 自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六轴评分模型（技术/主体/构图/光线/瞬间/美学）与 10 个题材垂直项
- 本地人脸聚类与跨拍摄的人脸库管理
- XMP/IPTC 导出，支持 Lightroom、Capture One 与 darktable sidecar 命名
- 交付核对：文件名与选片/取消清单比对，人工确认后才算交付

## 适用场景

- 拍完婚礼或活动后快速筛选保留、备选与淘汰照片
- 交付前核对交付目录文件名与客户确认的选片是否一致
- 导入 Lightroom/Capture One 前批量生成评分与标注
- 根据个人改判训练属于自己偏好的权重

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **AI culling & delivery checks for photographers**
> L149: 1. **Six-axis scores.** Review technique, subject, composition, light, moment and aesthetics. The per-axis models 
> L131: The walkthrough works without a cloud key. Keep the server on `127.0.0.1`. For local scoring, run `pixcull run /pa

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fcbe34c02505` · [字段定义](../../DATASET.md)*
