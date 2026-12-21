# taochangle/LingCast

⭐ 23 · TypeScript · 推送 2026-11-07 · [GitHub](https://github.com/taochangle/LingCast) · [官网](https://taochangle.github.io/LingCast/) · 个人维护 · 中文 README

**数字人直播系统：克隆语音+口型同步+自动主持**

面向主播/运营者的数字人直播系统，流水线为 Qwen 流式回复→CosyVoice3 语音克隆→MuseTalk 1.5 口型帧→FFmpeg/SRS 推流。支持手动播报、观众互动回复、自主主持、观众节目与换装（依赖预处理的 avatar 档案与面部缓存）。限制：Compose 文件不含模型权重与参考音频，单靠 Compose 无法获得完整 GPU 推流流水线，需按 runbook 单独准备模型环境；观众输入经注入与内容过滤但输出不保证完全安全。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Qwen SSE→CosyVoice3→MuseTalk 1.5→FFmpeg/SRS 完整推流管线
- Chrome 扩展采集评论区/礼物/点赞并按优先级播放（手动播报最高）
- 按 avatar、文本、源视频、音色指纹隔离的媒体缓存与预生成主持稿
- 换装流程：告别→静默转场→新形象进场→恢复互动

## 适用场景

- 用数字人 avatar 做直播间无人自动主持
- 在直播中自动回复观众评论并感谢礼物与点赞
- 为固定栏目（笑话/夸夸/晚安）轮换播放预置话术

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L9: **Qwen streaming replies → CosyVoice3 streaming speech → MuseTalk 1.5 lip-sync frames → FFmpeg / SRS streaming.**
> L52: |Speech and lip-sync|Resident CosyVoice3 and MuseTalk 1.5 in separate environments, Linux NVIDIA CUDA|
> L80: Source code and Compose files do not include model weights, reference audio, prepared face caches or private config

## 星数曲线

```mermaid
xychart-beta
    title "taochangle/LingCast 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-21"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-22 22 → 2026-12-21 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `29619834ec14` · [字段定义](../../DATASET.md)*
