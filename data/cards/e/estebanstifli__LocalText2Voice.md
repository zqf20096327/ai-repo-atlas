# estebanstifli/LocalText2Voice

⭐ 445 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/estebanstifli/LocalText2Voice) · [官网](https://andromedanova.com/localtext2voice.html) · 个人维护

**长篇有声书/播客/AI 视频的本地 TTS 桌面应用**

免费的 Windows/Linux 桌面应用（PySide6），将书籍、文章、脚本转为有声书、播客及长-form 视频。工作流覆盖脚本导入、分段旁白生成、人工审校、音频混合，以及 Video Storyboard 的场景规划、图像生成、动态装配与 MP4 渲染。支持 Piper、Kokoro、Chatterbox、IndexTTS-2.5 等本地 TTS 引擎（可完全离线），云端 API（OpenAI、ElevenLabs 等）为可选项；3.0 引入 audio.cpp 原生运行时与 MCP 集成。Windows 提供签名安装包，Linux 从源码运行，macOS 未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线 TTS 引擎：Piper/Kokoro/Chatterbox/IndexTTS-2.5/audio.cpp 等，数据留在本机
- IndexTTS-2.5 语音克隆与 8 种情感预设、Custom 描述控制
- Video Storyboard：从旁白生成可编辑视觉时间线并渲染 MP4
- MCP 集成与分段级编辑、中断续生成

## 适用场景

- 把长文/书籍离线制作成有声书或播客
- 从脚本生成带旁白的纪录片或动画视频
- 用参考录音克隆声音并控制情感朗读

## 场景标签

`语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L22: LocalText2Voice is a free desktop app for long-form AI voice and video production. It can run fully local and offli
> L24: The workflow is designed for long projects: import or write a script, generate narration, review and correct segmen
> L5:  Free, open-source AI production for long-form audio and video.

## 星数曲线

```mermaid
xychart-beta
    title "estebanstifli/LocalText2Voice 星数(近 20 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 394 --> 449
    line [404, 405, 407, 398, 407, 414, 418, 420, 422, 430, 432, 434, 437, 438, 439, 442, 443, 444, 445, 445]
```

2026-10-31 404 → 2026-12-03 445（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `69cb90f60674` · [字段定义](../../DATASET.md)*
