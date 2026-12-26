# duckmartians/G-Labs-Studio

⭐ 206 · 推送 2026-12-26 · [GitHub](https://github.com/duckmartians/G-Labs-Studio) · [官网](https://duckspace.net/g-labs-studio/) · 个人维护 · 中文 README

**创作者用自有账号批量生成 AI 图像与视频的桌面应用**

一款桌面应用，聚合多个图像/视频生成服务于统一界面：Google Flow（Veo 3.1、Omni Flash、Nano Banana）、Google Vids、Google Pics、GPT Image、Meta Vibes、Meta Muse、Dreamina 与 Grok。核心机制是批量队列：粘贴 prompt 列表或导入 .txt/Excel，按用户设定的并发数批量执行，支持 Run/Pause/Stop、失败行重试与会话恢复。另提供节点式 workflow 管线、时间线视频工具、本地图片放大（Real-ESRGAN 等）、角色库复用、MCP 与 REST API。需登录各平台账号，内置 BASIC/PLUS/MAX 付费套餐解锁不同工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 批量队列生成：prompt 列表/Excel 导入、可控并发、失败重试
- 聚合 8+ 个生成服务的账号接入，每页支持该平台的模型与比例
- 节点式 workflow 管线与视频时间线编辑、分片、抽帧工具
- 提供 MCP 服务器与 REST API 供 AI agent 调用自动化

## 适用场景

- 用我自己的 Google/ChatGPT/Meta 账号批量出图出视频
- 用节点工作流把 prompt→图片→视频串成管线
- 给 AI 编程助手接 MCP 接口自动跑生成任务
- 本地放大图片、拆分视频、给视频去水印

## 场景标签

`工作流自动化` `视频生成` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Một ứng dụng desktop để tạo hàng loạt ảnh &amp; video trên mọi nền tảng AI lớn - Google Flow (Veo 3.1, Omni Flash, 
> L90: - **Mọi trình tạo lớn, trong một ứng dụng** - Google Flow (ảnh + video), Google Vids, Google Pics, GPT Image, Meta 
> L91: - **Được thiết kế để làm hàng loạt** - dán một danh sách prompt (mỗi dòng một prompt) hoặc nhập tệp `.txt`/Excel; m

## 星数曲线

```mermaid
xychart-beta
    title "duckmartians/G-Labs-Studio 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 25 --> 40
    line [26, 32, 35, 37, 38, 39, 39]
```

2026-12-06 26 → 2026-12-26 39（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `419bd878eebc` · [字段定义](../../DATASET.md)*
