# PurpleDoubleD/locally-uncensored

⭐ 10,446 · TypeScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/PurpleDoubleD/locally-uncensored) · [官网](https://locallyuncensored.com) · 个人维护

**面向桌面用户的本地 AI 一站式应用：聊天、生图生视频与编程代理**

开源（AGPL-3.0）桌面应用，集成聊天、图像与视频生成、编码代理与通用代理模式，全部可在本地运行，无需 Docker、终端或配置文件。首次启动向导自动安装本地 AI 引擎与 ComfyUI；模型管理器按硬件标记适配模型并一键下载。提供 Windows、Linux、macOS（Apple Silicon）安装包与 Android APK。硬件门槛：聊天需 8 GB 内存，图像生成建议 6–8 GB 显存，大视频模型 12 GB 以上；可选 LU Cloud 云端运行大模型。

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

- 本地运行聊天、图像、视频生成与编码代理，无需终端/Docker/云
- 编码代理先展示 diff 再应用修改，运行测试并读取失败结果
- 本地 API 把本地模型暴露为 OpenAI 兼容地址供其他工具使用
- 支持语音对话、电脑控制（Beta）、MCP 服务器接入与权限门控

## 适用场景

- 在个人电脑上本地运行聊天与图像视频生成模型
- 用编码代理对本地仓库做受限修改并审阅 diff
- 让代理模式执行网页搜索、文件读写与代码执行等长任务
- 在本地机器上与自己的文档进行问答

## 场景标签

`编码 Agent` `图像生成` `视频生成` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L5: **The all-in-one local AI studio for your desktop. Chat, images, video and a coding agent in one app. Install it, pi
> L30: - **What it is:** one desktop app for AI on your own machine: chat, a coding agent, images and video. Free and open
> L99: **Chat.** Models that answer directly, without refusals, next to the mainstream ones in the same menu. Thinking is 

## 星数曲线

```mermaid
xychart-beta
    title "PurpleDoubleD/locally-uncensored 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4182 --> 11015
    line [4751, 4770, 4792, 4821, 4852, 4863, 4883, 4949, 5109, 5197, 6538, 7676, 8023, 8244, 8699, 9191, 9447, 9764, 9826, 9899, 9980, 10048, 10102, 10146, 10253, 10389, 10446]
```

2026-11-28 4,751 → 2026-12-27 10,446（+5,695）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a3b2471e9a82` · [字段定义](../../DATASET.md)*
