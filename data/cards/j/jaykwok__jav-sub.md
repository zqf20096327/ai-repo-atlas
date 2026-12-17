# jaykwok/jav-sub

⭐ 77 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/jaykwok/jav-sub) · [官网](https://github.com/jaykwok/jav-sub/releases/latest) · 个人维护 · 中文 README

**为日语视频本地一键生成日/中/双语 SRT 字幕**

Windows 桌面工具：选择视频后自动完成日语语音识别与说话人时间轴（MOSS-Transcribe-Diarize BF16）、翻译（本地 Hy-MT3-7B Q4 或 OpenAI 兼容 API）与 SRT 排版导出。首次启动自动安装 Python 依赖、下载 CUDA 推理运行库（llama.cpp + cudart）与模型；已完成的识别与翻译结果缓存复用，支持断点续跑与在线一键升级。要求 Windows 10/11 与支持 CUDA 的 NVIDIA 显卡，API 翻译需支持 Responses 接口的服务。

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

- 本地语音识别+本地翻译全离线流程，默认零配置
- MOSS-Transcribe-Diarize 提供时间轴与说话人分离
- API 翻译走 OpenAI 兼容 /responses 接口，默认 OpenRouter
- 识别/翻译结果缓存复用，中断后可恢复

## 适用场景

- 给无字幕的日语视频批量生成中文或双语字幕
- 无网络或不想配置 API 时离线出字幕
- 只需要日文 SRT 时间轴时选仅日文模式

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **为日语视频一键生成日文、中文或双语 SRT 字幕。** 在本机桌面窗口选好视频，自动完成日语识别、时间轴对齐、翻译（本地或 API）与字幕排版导出。
> L20: |**显卡**|NVIDIA 独立显卡，推荐 **8 GB 及以上显存**（需支持 CUDA；仅语音识别最低 4 GB 显存）|
> L34: |本地 CUDA 推理运行库（`llama.cpp` + `cudart`）|启动后在后台自动下载到 `models\runtime\llama-cpp\`（语音识别与本地翻译共用）|~650 MB|

## 星数曲线

```mermaid
xychart-beta
    title "jaykwok/jav-sub 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 58 --> 78
    line [59, 60, 62, 63, 64, 65, 66, 67, 69, 72, 73, 74, 76, 77]
```

2026-11-27 59 → 2026-12-17 77（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `2b92a237d418` · [字段定义](../../DATASET.md)*
