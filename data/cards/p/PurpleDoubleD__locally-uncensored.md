# PurpleDoubleD/locally-uncensored

⭐ 5,109 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/PurpleDoubleD/locally-uncensored) · [官网](https://locallyuncensored.com) · 个人维护

**本地桌面 AI 一体化工作台：聊天、图像视频生成与编码 Agent**

一个免费开源（AGPL-3.0）的桌面应用，将聊天、图像与视频生成、编码 Agent、语音对话与屏幕操作整合在同一窗口。安装时自动安装 AI 引擎与 ComfyUI，模型管理器按硬件标注适配模型并一键下载，可联动已装的 Ollama/LM Studio。提供 Windows/Linux/macOS/Android 安装包，无需 Docker、终端或云。可选 LU Cloud 以积分或订阅在托管 GPU 上运行大模型，本地模式免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 首次启动向导自动安装 AI 引擎与 ComfyUI，无需终端与配置文件
- 模型管理器按硬件标注适配模型，联动已有 Ollama/LM Studio 的模型
- 编码 Agent 先展示 diff 再应用，支持逐块审查与回退
- 本地 OpenAI 兼容 API 地址，使其他编码工具复用同一批本地模型

## 适用场景

- 在没有 Docker 和终端的电脑上运行本地聊天与图像生成
- 用带 diff 审查的编码 Agent 在本地改代码
- 在同一 GPU 上做角色训练（LoRA）与图像/视频创作
- 通过局域网或隧道从手机访问家里电脑上的模型

## 场景标签

`编码 Agent` `图像生成` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **The all-in-one local AI studio for your desktop. Chat, images, video and a coding agent in one app. Install it, pi
> L30: - **What it is:** one desktop app for AI on your own machine: chat, a coding agent, images and video. Free and open
> L79: 1. **Install.** Run the installer like any other program. On first launch a wizard looks for an AI engine that is a

## 星数曲线

```mermaid
xychart-beta
    title "PurpleDoubleD/locally-uncensored 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3441 --> 5260
    line [3592, 3693, 3840, 4058, 4183, 4241, 4277, 4315, 4350, 4400, 4457, 4505, 4540, 4594, 4638, 4708, 4730, 4751, 4770, 4792, 4821, 4852, 4863, 4883, 4949, 5109, 5109]
```

2026-11-08 3,592 → 2026-12-08 5,109（+1,517）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c75826da70a3` · [字段定义](../../DATASET.md)*
