# xiaohui5206/let-ai-read-video

⭐ 76 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/xiaohui5206/let-ai-read-video) · 个人维护 · 中文 README

**本地视频转文字稿+关键帧的 Web UI 工具，供 AI 与人阅读视频**

在本机将 B 站视频链接、本地文件或客户端缓存处理成带逐句时间戳的文字稿与关键帧，并自动导出 PDF。文字稿由本地 Whisper 模型转写（tiny/small/medium 三档），抽帧基于 ffmpeg，支持目标帧数、自定义间隔、关键字定位补帧与相似帧去重。Web UI 仅监听 127.0.0.1，另保留 watch.py 命令行与 SKILL.md Agent 工作流。要求 Windows + Python 3.10+，首次安装需联网下载依赖与模型权重；N 卡可通过 CUDA 提速，模型权重首次使用需联网下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Whisper 三档模型转写，输出 TXT/SRT/JSON
- ffmpeg 抽帧：目标帧数 1–3000、间隔 0.5–600 秒、关键字定位补帧
- 关键帧去重与自动 PDF 导出（每页 1/2/6 帧版式）
- watch.py 命令行与 SKILL.md Agent 工作流与 Web UI 共存

## 适用场景

- 把一小时的视频离线转成带时间戳的文字稿和关键帧
- 给本地 AI agent 提供视频阅读能力
- 按关键字回到视频对应时刻截取画面
- 生成图解讲义式的 PDF 笔记

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L25: - **文字稿**：本地 Whisper 语音转写，带逐句时间戳；转写模型三档可选（快速 tiny / 均衡 small / 精准 medium，仅影响文字稿质量），TXT / SRT / JSON 全出
> L34: *Give any AI agent the ability to truly watch videos — local media preprocessing, zero external audio/video APIs. O

## 星数曲线

```mermaid
xychart-beta
    title "xiaohui5206/let-ai-read-video 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-22"]
    y-axis "stars" 66 --> 77
    line [67, 69, 70, 69, 70, 71, 72, 73, 74, 75, 76, 76]
```

2026-11-23 67 → 2026-12-22 76（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f60ebd2dc43a` · [字段定义](../../DATASET.md)*
