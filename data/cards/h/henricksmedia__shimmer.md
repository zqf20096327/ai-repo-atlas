# henricksmedia/shimmer

⭐ 35 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/henricksmedia/shimmer) · [官网](https://treqmusic.com/tools/shimmer) · 个人维护

**给 Suno/Udio 等 AI 音乐去伪影并做母带的离线工具**

Shimmer 是一个本地运行的离线母带工作台，按信号顺序分三区处理：先用 AI Sweep 扫描并移除生成器残留的梳状音、嘶声与金属泛音，再从 8 种母带风格、12 段参量 EQ 与参考轨匹配中选择塑造方案，最后按 LUFS 目标输出并生成 Seed JSON 存档。支持四个同步监听通道，可单独试听被移除的内容。以源码包分发，需 Python 3.11+，通过 uv 自动构建私有环境后以浏览器访问本地服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Fingerprint Shield 以 4 门检测器 100% 本地扫描单轨/专辑/子文件夹
- 4 通道同步监听，含 +24 dB 限幅的 Removed 通道验证移除内容
- 8 种母带风格、双级 true-peak limiter 与 Custom LUFS（−16 至 −6）
-  spectrogram 频点标签可点击独听单一移除频率

## 适用场景

- 清理 Suno/Udio 生成曲目中的高频伪影后发行
- 对照参考轨做响度与音色匹配的母带处理
- 批量检测本地曲库中哪些曲目含 AI 指纹

## 场景标签

 · 领域:音频/音乐制作工具

## 证据(README 行号)

> L7: *A free, offline mastering studio built for tracks made with Suno, Udio, and other AI music tools.*
> L35: Shimmer is a full-canvas **3-Zone Mastering Studio** that runs in exact signal
> L64: - **AI Fingerprint Shield & Local AI Detector.** A dedicated **AI Detector**

## 星数曲线

```mermaid
xychart-beta
    title "henricksmedia/shimmer 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 24 --> 36
    line [25, 26, 27, 28, 29, 32, 33, 34, 35, 35]
```

2026-11-24 25 → 2026-12-23 35（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `926c4c7989fd` · [字段定义](../../DATASET.md)*
