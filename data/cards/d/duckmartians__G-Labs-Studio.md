# duckmartians/G-Labs-Studio

⭐ 206 · 推送 2026-12-26 · [GitHub](https://github.com/duckmartians/G-Labs-Studio) · [官网](https://duckspace.net/g-labs-studio/) · 组织维护 · 中文 README

**桌面应用：用自有账号在各 AI 平台批量生成图像与视频**

面向内容创作者的桌面应用，将 Google Flow（Veo 3.1、Omni Flash、Nano Banana）、Google Vids、Google Pics、GPT Image、Meta Vibes、Meta Muse、Dreamina、Grok 等生成服务聚合到统一界面，通过用户自己的账号进行批量生成。核心机制：粘贴 prompt 列表或导入 txt/Excel 入队、可调并发数、节点式 Workflow 流水线、角色库（@名称 引用）、视频时间线编辑与本地图像放大（Real-ESRGAN 等），并提供 MCP 与 REST API 供外部 agent 调用。需登录并选择 BASIC/PLUS/MAX 套餐，账号同时仅在一台设备运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合多个 AI 生成平台，批量 prompt 队列与可调并发
- 节点式 Workflow 流水线（prompt→图像→视频→抽帧→下一段）
- 角色库 @名称 跨页面保持角色一致性
- MCP 与 REST API、本地图像放大（Real-ESRGAN/UltraSharp 等）

## 适用场景

- 用自有 ChatGPT/Google/Meta 账号批量生成图片和视频
- 把 prompt 列表跑成队列并控制并发数量
- 用节点工作流串联生图、生视频、抽帧与拼接
- 通过 MCP 让 Claude Code 等 agent 调度生成任务

## 场景标签

`工作流自动化` `图像生成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Một ứng dụng desktop để tạo hàng loạt ảnh &amp; video trên mọi nền tảng AI lớn - Google Flow (Veo 3.1, Omni Flash, 
> L91: - **Mọi trình tạo lớn, trong một ứng dụng** - Google Flow (ảnh + video), Google Vids, Google Pics, GPT Image, Meta 
> L205: MCP & REST API

## 星数曲线

```mermaid
xychart-beta
    title "duckmartians/G-Labs-Studio 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-27"]
    y-axis "stars" 8 --> 224
    line [26, 32, 35, 37, 38, 39, 206]
```

2026-12-06 26 → 2026-12-27 206（+180）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ef19bc84136a` · [字段定义](../../DATASET.md)*
