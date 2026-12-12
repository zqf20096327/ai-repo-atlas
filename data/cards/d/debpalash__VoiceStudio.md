# debpalash/VoiceStudio

⭐ 125,782 · Python · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/debpalash/VoiceStudio) · [官网](https://voicestudio.sh) · 组织维护

**本地运行的语音工作台：克隆、配音、转写与有声书制作**

以桌面/移动应用形式提供的全本地语音工作室，默认引擎为 k2-fsa/OmniVoice，可在 Model Manager 中选择其他引擎并按需下载模型。功能包括语音克隆、按文字描述生成声音、视频翻译配音、悬浮听写组件、本地转写、有声书与批处理任务，覆盖 646 种语言。通过本地 API、MCP、recipes 与 watch folders 支持自动化。AGPL-3.0 许可；另提供付费 Pro（商业许可、多机协作）与尚未上线的 Cloud 托管 API；模型权重许可需逐一查看。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 42,89 位贡献者
- 涨星:近 1 天 **+3,065**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- 语音克隆、声音设计、视频配音、听写、转写与有声书在单一应用内完成
- 本地优先运行，CPU 可用，支持 CUDA/ROCm/Vulkan/Metal 加速
- Model Manager 按需下载模型与引擎，含 dozens 种引擎可选
- 提供本地 API、MCP、CLI 与 watch folders 的自动化接口

## 适用场景

- 在本地把参考录音克隆成目标语音并批量生成
- 给视频做按时长对齐的多语种配音
- 无 GPU 设备上离线听写与转写
- 把长文本批量制作为有声书

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5:  AI voice studio. On your device.
> L70: Start with **VoiceStudio** (default, powered by k2-fsa/OmniVoice), or pick from dozens of other engines in the Mode
> L76: Everything above is free, runs on your own hardware and needs no account. Pro and Cloud are optional.

## 星数曲线

```mermaid
xychart-beta
    title "debpalash/VoiceStudio 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 107414 --> 127451
    line [109083, 109878, 110540, 111230, 111897, 112757, 113486, 114222, 115376, 115899, 116450, 117158, 118353, 118873, 119354, 119755, 120274, 120989, 121630, 122142, 122813, 123473, 124388, 125278, 125782]
```

2026-11-12 109,083 → 2026-12-12 125,782（+16,699）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d1e7c3a3f45f` · [字段定义](../../DATASET.md)*
