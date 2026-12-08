# kigner/audio.cpp-webui

⭐ 449 · C++ · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/kigner/audio.cpp-webui) · 个人维护 · 中文 README

**本地音频工作台：语音合成、识别、翻译配音、实时语音与音乐生成**

以 WebUI 形式整合本地音频模型，覆盖语音合成与克隆、语音识别与字幕导出、视频翻译配音、实时语音对话、全局听写、音乐/音效生成及人声分离等音频工具。音频推理由 ggml 驱动的纯 C++ 后端完成，按 CUDA→Vulkan→CPU 顺序自动选择后端；对话与翻译可接入用户自行配置的本地或云端语言模型。提供 Windows 便携包（内置 Python 依赖），也可从源码构建后端并自建 Python 环境；模型中心管理 158 个模型家族的下载与加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 C++（ggml）音频推理后端，无需 Python 即可推理
- 模型中心 158 个家族 / 227 个条目的下载与加载管理
- 实时语音对话支持同 Wi-Fi 手机扫码接入，自动跟随口说语言
- 视频翻译配音流程含分段合成与可选背景音乐保留混音

## 适用场景

- 把文稿转成配音或播客语音
- 给视频转录、翻译并生成配音字幕
- 在本机进行语音克隆和实时角色语音对话
- 生成音效音乐并做人声伴奏分离

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L22: Aixora Audio brings local audio models into one workspace. Turn text into voiceovers, transcribe recordings into su
> L30: |Speech synthesis and voice cloning|Enter text, choose a preset voice or reference recording, generate and listen; 
> L64: The main instructions below target **Windows x64 with PowerShell**. To run from source, build the C++ backend first

## 星数曲线

```mermaid
xychart-beta
    title "kigner/audio.cpp-webui 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 416 --> 452
    line [419, 423, 426, 427, 428, 432, 433, 435, 434, 437, 438, 442, 441, 443, 444, 445, 446, 448, 449, 449]
```

2026-11-08 419 → 2026-12-08 449（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `57170a74545e` · [字段定义](../../DATASET.md)*
