# Leo6Leo/whispr-stream

⭐ 23 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Leo6Leo/whispr-stream) · [官网](https://leo6leo.github.io/whispr-stream/) · 个人维护

**macOS 本地实时语音听写应用，光标处直接出文字**

开源 macOS 听写应用，基于 Qwen3-ASR 与 MLX 在 Apple silicon 上本地运行流式语音转文字，输入光标处直接插入文本。支持句中切换多语言、自定义词汇、语音短语扩展为常用文本、浮动 HUD 与可配置录音快捷键（默认右 Option）。无账户、无服务器、不上传音频；引擎与模型按需下载并留在本机。提供 Homebrew 安装包、GitHub Releases 二进制和源码构建（需 Xcode、Python 3.12）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Qwen3-ASR（0.6B/1.7B）通过 MLX 本地推理，不上传音频
- 非流式模型通过反复转写完整语句生成实时预览
- 句中多语言切换与自定义词汇/语音快捷短语
- 支持转写系统音频（视频/通话/播客）而非仅麦克风

## 适用场景

- 在任意应用中用语音代替键盘输入笔记和邮件
- 写代码或操作终端时口述插入文本
- 离线/隐私环境下转写会议或播客音频

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: WhisprStream is an open-source macOS dictation app that types at your cursor while you speak. It runs locally, keeps
> L44: 4. Choose a speech model. Qwen3-ASR 0.6B is the recommended download at approximately 1.9 GB. Qwen3-ASR 1.7B is app

## 星数曲线

```mermaid
xychart-beta
    title "Leo6Leo/whispr-stream 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-15", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-23 22 → 2026-12-22 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `06974b37c90c` · [字段定义](../../DATASET.md)*
