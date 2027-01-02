# PurpleDoubleD/locally-uncensored

⭐ 10,831 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/PurpleDoubleD/locally-uncensored) · [官网](https://locallyuncensored.com) · 个人维护

**本地 AI 桌面工作台：聊天、图像视频生成与编码 Agent 一体**

一个开源桌面应用（AGPL-3.0），将聊天、图像与视频生成（Create）、编码 Agent 与通用 Agent 整合在同一窗口，强调无需 Docker、终端或配置文件。首次启动向导可自动安装 AI 引擎与 ComfyUI，模型管理器按硬件标记适配模型并一键下载，也可链接已有的 Ollama、LM Studio 模型。提供 Windows、Linux、macOS（Apple Silicon）安装包与 Android APK；本地模式免费，另有可选的 LU Cloud 托管 GPU 服务按积分或订阅收费。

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

- 聊天、Create（图像/视频）、Code、Agent 四个标签共存于一个窗口
- 首次启动向导自动安装 AI 引擎与 ComfyUI，模型一键下载
- 编码 Agent 显示 diff 后再应用更改，支持逐块审阅与回退
- 本地 API 把本地模型暴露为 OpenAI 兼容地址供其他工具调用

## 适用场景

- 在本机无终端操作地运行本地大模型聊天
- 在同一应用里生成图像、视频并训练角色 LoRA
- 用编码 Agent 修改仓库代码并预览 diff
- 手机通过局域网访问家中电脑上的模型

## 场景标签

`编码 Agent` `图像生成` `视频生成` `微调` · 领域:编码与开发

## 证据(README 行号)

> L5: **The all-in-one local AI studio for your desktop. Chat, images, video and a coding agent in one app. Install it, pi
> L30: - **What it is:** one desktop app for AI on your own machine: chat, a coding agent, images and video. Free and open
> L82: 2. **Pick a model.** The model manager marks which models fit your hardware and downloads them in one click. It wor

## 星数曲线

```mermaid
xychart-beta
    title "PurpleDoubleD/locally-uncensored 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4271 --> 11384
    line [4863, 4883, 4949, 5109, 5197, 6538, 7676, 8023, 8244, 8699, 9191, 9447, 9764, 9826, 9899, 9980, 10048, 10102, 10146, 10253, 10389, 10446, 10537, 10667, 10750, 10792, 10792]
```

2026-12-04 4,863 → 2027-01-02 10,792（+5,929）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `392907eae710` · [字段定义](../../DATASET.md)*
