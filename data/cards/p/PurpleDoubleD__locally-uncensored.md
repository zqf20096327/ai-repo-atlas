# PurpleDoubleD/locally-uncensored

⭐ 6,538 · TypeScript · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/PurpleDoubleD/locally-uncensored) · [官网](https://locallyuncensored.com) · 个人维护

**本地桌面 AI 一体化工作台：聊天、图像视频生成与编码代理**

面向桌面端的本地 AI 应用，将聊天、图像与视频生成、编码代理和通用 Agent 工具集成在同一窗口。本地模式下模型在用户机器上运行，无需 Docker、终端或配置文件；首次启动向导可自动安装推理引擎与 ComfyUI。支持从 Ollama/LM Studio 链接已有模型，模型管理器按硬件标记适配项。可选 LU Cloud 在托管 GPU 上运行大模型（信用包或月费订阅），本地模式免费。支持 Windows、Linux、macOS（Apple Silicon）与 Android。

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

- 同一窗口集成 Chat、Create、Code、Agent 四个标签页
- 模型管理器按硬件标记适配模型并一键下载，可链接 Ollama/LM Studio 已存模型
- 编码代理先展示 diff 再应用修改，支持逐块审阅与回退
- 本地 API 将本地模型暴露为 OpenAI 兼容地址供其他工具调用

## 适用场景

- 在个人电脑上离线运行聊天与图像视频生成
- 用编码代理改代码并逐块审阅变更
- 通过 Agent 工具执行搜索、文件读写与代码执行
- 从手机经局域网访问家用电脑上的模型

## 场景标签

`聊天机器人` `编码 Agent` `图像生成` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L30: - **What it is:** one desktop app for AI on your own machine: chat, a coding agent, images and video. Free and open
> L31: - **Who it is for:** anyone who wants local AI without a terminal, Docker or config files, from first try to daily 

## 星数曲线

```mermaid
xychart-beta
    title "PurpleDoubleD/locally-uncensored 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3810 --> 6786
    line [4058, 4183, 4241, 4277, 4315, 4350, 4400, 4457, 4505, 4540, 4594, 4638, 4708, 4730, 4751, 4770, 4792, 4821, 4852, 4863, 4883, 4949, 5109, 5197, 6538, 6538]
```

2026-11-12 4,058 → 2026-12-11 6,538（+2,480）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b53628284fb9` · [字段定义](../../DATASET.md)*
