# estebanstifli/LocalText2Voice

⭐ 461 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/estebanstifli/LocalText2Voice) · [官网](https://andromedanova.com/localtext2voice.html) · 个人维护

**本地优先的桌面应用：把文稿变有声书、播客与长视频**

基于 Python 与 PySide6 的 Windows/Linux 桌面应用，覆盖从文稿到成品的流程：导入或编写脚本、生成分段旁白、逐段审校修正、合成音频混音，再经 Video Storyboard 规划场景、生成图像与视频片段并渲染 MP4。TTS 引擎以本地离线为主（Piper、Kokoro、Chatterbox、Qwen3 TTS、IndexTTS-2.5 等），云端 API 为可选项；支持语音克隆、情绪标记与 MCP 集成。macOS 未获官方支持，Linux 需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线 TTS 引擎目录：Piper、Kokoro、Chatterbox、Qwen3 TTS、IndexTTS-2.5、audio.cpp 系列等
- 可选 audio.cpp 原生引擎（Higgs、Fish Audio、CosyVoice3、VoxCPM），Windows 提供 CPU/CUDA/Vulkan 包
- IndexTTS-2.5 语音克隆与 8 种情绪预设及自定义情绪描述
- Video Storyboard（Beta）：可编辑时间线、50 种内置图像风格、批量视频生成与 MP4 渲染

## 适用场景

- 把书籍、文章、笔记转成有声书或播客
- 从剧本生成带旁白与画面的纪录片或动画短片
- 离线环境下在本地完成长篇语音制作
- 逐段审校并修正旁白后再导出成品

## 场景标签

`语音合成` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L22: LocalText2Voice is a free desktop app for long-form AI voice and video production. It can run fully local and offli
> L24: The workflow is designed for long projects: import or write a script, generate narration, review and correct segmen
> L185: ## System Requirements (Guidance)

## 星数曲线

```mermaid
xychart-beta
    title "estebanstifli/LocalText2Voice 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-26", "2026-12-27"]
    y-axis "stars" 441 --> 462
    line [442, 443, 444, 445, 446, 447, 448, 449, 452, 453, 454, 457, 458, 459, 460, 461]
```

2026-11-28 442 → 2026-12-27 461（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `2e37d5c2b6aa` · [字段定义](../../DATASET.md)*
