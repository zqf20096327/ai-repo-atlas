# nay-cat/ChromeChat

⭐ 17 · JavaScript · 推送 2026-12-26 · [GitHub](https://github.com/nay-cat/ChromeChat) · [官网](https://nay-cat.github.io/ChromeChat/) · 个人维护

**在 Chrome 内本地运行 Gemini Nano 的离线 PWA 聊天应用**

基于 Chrome 内置模型与 Prompt API 的网页聊天应用，无需服务器与 API key，下载约 4 GB 模型后可完全离线运行。支持附加图片、PDF、文本与代码（每条消息最多 5 个文件），聊天可导出为 .crchat 并重新导入，设置可修改名称、系统提示词与采样创造性（samplingMode）。站点注册于 Google 与 Microsoft 的 origin trials，用于试用 Prompt API 新特性。数据保留在浏览器本地存储，空间不足时删除最旧聊天；不支持手机端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内置模型本地推理，无需服务器与 API key，离线可用
- 每条消息可附加最多 5 个文件（图片/PDF/文本/代码）
- 聊天导出/导入为 .crchat 格式
- 通过 origin trials 试用 Prompt API 新特性（samplingMode 等）

## 适用场景

- 不想把对话数据发到在线服务器的本地聊天
- 在无网络环境下与浏览器内置模型对话
- 试用 Chrome/Edge Prompt API 的最新能力

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Chat with the AI model that comes inside your browser. No server, no API key, and it works offline.
> L21: - **Chrome 148** or newer, with Gemini Nano. Nothing to enable. Needs 22 GB free, and more than 4 GB of VRAM or 16 

## 星数曲线

```mermaid
xychart-beta
    title "nay-cat/ChromeChat 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-12", "2026-12-29"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-11-30 15 → 2026-12-29 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f7240b0533f0` · [字段定义](../../DATASET.md)*
