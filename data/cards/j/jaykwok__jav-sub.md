# jaykwok/jav-sub

⭐ 66 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/jaykwok/jav-sub) · [官网](https://github.com/jaykwok/jav-sub/releases/latest) · 个人维护 · 中文 README

**为 JAV 日语视频一键生成日/中/双语 SRT 字幕的本地工具**

Windows 桌面程序：选择视频后自动完成日语语音识别、时间轴与说话人分离、翻译（本地或 API）及 SRT 排版导出。语音识别用 MOSS-Transcribe-Diarize BF16，本地翻译默认启用 Hy-MT3-7B Q4，也可配置 OpenAI 兼容 /responses 接口的 API Key。发布包内置 FFmpeg，首次启动自动安装 Python 依赖并按需下载模型；支持在线一键升级、ZIP 覆盖升级与任务中断缓存续跑。要求 Windows 10/11 与支持 CUDA 的 NVIDIA 显卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线路径：语音识别与 Hy-MT3-7B 翻译默认零配置、免费运行
- 支持 OpenAI 兼容 /responses 接口的 API 翻译与术语表
- 已完成识别/翻译结果自动缓存，任务中断可续跑
- 内置启动器与 FFmpeg 的 Windows 发布包，双击即用

## 适用场景

- 给日语视频批量生成中文字幕或双语 SRT
- 无网络/API Key 环境下离线完成识别与翻译
- 需要说话人时间轴的长视频字幕制作

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: **为日语视频一键生成日文、中文或双语 SRT 字幕。** 在本机桌面窗口选好视频，自动完成日语识别、时间轴对齐、翻译（本地或 API）与字幕排版导出。
> L34: |本地 CUDA 推理运行库（`llama.cpp` + `cudart`）|启动后在后台自动下载到 `models\runtime\llama-cpp\`（语音识别与本地翻译共用）|~650 MB|

## 星数曲线

```mermaid
xychart-beta
    title "jaykwok/jav-sub 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 58 --> 67
    line [59, 60, 62, 63, 64, 65, 66, 66]
```

2026-11-27 59 → 2026-12-08 66（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a2bd51b3e0d3` · [字段定义](../../DATASET.md)*
