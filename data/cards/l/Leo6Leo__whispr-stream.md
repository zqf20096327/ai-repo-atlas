# Leo6Leo/whispr-stream

⭐ 25 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Leo6Leo/whispr-stream) · [官网](https://leo6leo.github.io/whispr-stream/) · 个人维护

**macOS 本地流式语音输入应用，说话即打字**

开源 macOS 听写应用，运行于 Apple silicon，基于 Qwen3-ASR 经 MLX 在本地进行流式语音转文字，将转写文本直接插入光标处。支持句中切换语言、自定义词汇、语音短语扩展、系统音频转写与可配置快捷键。无需账号、服务器或上传音频；引擎与模型按需下载后驻留本机。应用为 MIT 许可，公开构建自签名未经 Apple 公证，首次启动需在系统设置中放行。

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

- 本地流式转写，浮动 HUD 实时显示，音频不上传
- 多语言听写，支持句中切换语言
- 非流式模型通过反复重读生成实时预览
- 支持系统音频转写与麦克风优先级设置

## 适用场景

- 在任意应用中用语音代替键盘输入文字
- 会议或播客等系统音频的本地转写
- 中英混合等多语言语音的本地听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: WhisprStream is an open-source macOS dictation app that types at your cursor while you speak. It runs locally, keeps
> L44: 4. Choose a speech model. Qwen3-ASR 0.6B is the recommended download at approximately 1.9 GB. Qwen3-ASR 1.7B is app

## 星数曲线

```mermaid
xychart-beta
    title "Leo6Leo/whispr-stream 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21 --> 26
    line [22, 23, 25, 25]
```

2026-11-27 22 → 2026-12-26 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `bd09fb174b39` · [字段定义](../../DATASET.md)*
