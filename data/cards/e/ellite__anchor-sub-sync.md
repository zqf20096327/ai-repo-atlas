# ellite/anchor-sub-sync

⭐ 27 · Python · AGPL-3.0 · 推送 2026-11-20 · [GitHub](https://github.com/ellite/anchor-sub-sync) · [官网](https://anchor.henrique.pt) · 个人维护

**用 Whisper 对齐音轨的字幕同步与翻译 CLI 工具**

GPU 加速的命令行工具：读取视频音轨，通过 WhisperX（或可选 Parakeet）转写并做音素级强制对齐，将 .srt/.ass 字幕逐行贴到语音时间戳上，含漂移校正与插值补全；另提供基于 NLLB 的上下文翻译、从视频直接生成字幕、字幕格式转换、烧录与封装提取。支持以本地 API 服务器运行，对接 Subtitle Edit 的自动翻译接口，可通过 HTTP 队列音频同步任务。安装依赖 PyTorch 与 CTranslate2，需按硬件选择对应构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WhisperX 音频对齐实现字幕自动同步，含漂移校正与时间线插值
- NLLB 上下文翻译，支持双语 preserved 与自动排版
- 本地 API 模式兼容 Subtitle Edit Auto-Translate，支持 token 鉴权与 allowed_dirs 限制
- 支持参考字幕同步、帧率重定时、同步状态检查

## 适用场景

- 批量把整季剧集的字幕对齐到视频
- 为没有字幕的视频从音轨直接生成字幕
- 在本地跑翻译引擎并接入 Subtitle Edit 使用

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L13: **Anchor** is a GPU-accelerated tool that automatically synchronizes subtitle files (.srt, .ass) to video files usi
> L34: * **GPU:** GPU Recommended, CPU only is possible (but slower)

## 星数曲线

```mermaid
xychart-beta
    title "ellite/anchor-sub-sync 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-22 27 → 2026-12-21 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2b2aaf289ce0` · [字段定义](../../DATASET.md)*
