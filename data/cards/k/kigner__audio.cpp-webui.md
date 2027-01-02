# kigner/audio.cpp-webui

⭐ 465 · C++ · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/kigner/audio.cpp-webui) · 个人维护 · 中文 README

**本地音频工作室：文字转语音、录音转字幕、视频翻译配音全走本地模型**

基于 ggml 的纯 C++ 音频推理引擎（audio.cpp）配套 WebUI 工作区，聚合语音合成与克隆、语音识别与字幕导出、视频翻译配音、实时语音对话、全局听写、音乐与音效生成、人声分离降噪等任务。音频模型经 CUDA→Vulkan→CPU 后端本地运行；对话与翻译可配置接入本地或云端语言模型。Windows 提供免编译便携包（内置 Python 依赖），源码方式需先编译 C++ 后端再配置 Python 3.11 环境，Linux 为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C++（ggml）音频推理引擎，无 Python 推理依赖，支持 CUDA/Vulkan/CPU 三种后端
- 工作台覆盖 186 个模型族、274 个条目，含模型下载/加载/删除管理
- TinyASR 离线 CPU 语音转时间轴字幕，可预览纠错并复用于配音
- 实时语音对话支持扫码从同 Wi-Fi 手机呼叫，自动跟随所说语言

## 适用场景

- 把文字稿生成为配音，或用参考录音克隆音色
- 离线转录录音/视频并校正导出字幕，再用于视频配音
- 同 Wi-Fi 下用手机与所选角色进行实时语音对话
- 分离人声与伴奏、降噪增强等音频处理

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L22: Aixora Audio brings local audio models into one workspace. Turn text into voiceovers, transcribe recordings into su
> L52: The portable package includes Python and runtime dependencies. The launcher selects an available backend in **CUDA 
> L30: |Speech synthesis and voice cloning|Enter text, choose a preset voice or reference recording, generate and listen; 

## 星数曲线

```mermaid
xychart-beta
    title "kigner/audio.cpp-webui 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 442 --> 467
    line [444, 445, 446, 448, 449, 450, 451, 452, 453, 454, 456, 457, 458, 459, 460, 461, 462, 465, 465]
```

2026-12-03 444 → 2027-01-02 465（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9642f5d7a95c` · [字段定义](../../DATASET.md)*
