# duckmartians/G-Labs-Studio

⭐ 39 · 推送 2026-12-24 · [GitHub](https://github.com/duckmartians/G-Labs-Studio) · [官网](https://duckspace.net/g-labs-studio/) · 个人维护

**桌面应用：用自有账号批量生成多平台 AI 图像与视频**

面向需要成批产出 AI 图像/视频的用户：在同一桌面应用内接入 Google Flow（Veo 3.1、Omni Flash、Nano Banana）、Google Vids、Google Pics、GPT Image、Meta Vibes、Meta Muse、Dreamina 与 Grok，用户绑定自有账号后逐行提交 prompt。机制包括队列管理（Run/Pause/Stop）、可配并发数、粘贴或导入 txt/Excel 的 prompt 列表、按文件名自动匹配参考图、`@名称` 角色库、节点式 workflow 管线、时间线视频工具与本地图像放大（Real-ESRGAN 等）。提供 MCP 与 REST API 供 AI agent 调用。需登录并选择 BASIC/PLUS/MAX 套餐，单账号限一台设备同时使用。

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

- 8 个平台批量生成：队列、并发数控制、失败行重试、会话恢复
- 节点式 workflow：prompt→图片→视频→拆帧→下一视频，可存为 .json
- 角色库：参考图+声音+备注，prompt 中以 @名称 复用
- MCP 与 REST API 供 AI agent 自动化调用；内置视频时间线编辑与去水印工具

## 适用场景

- 把一批 prompt 挂队列后并行跑出成套图片/视频
- 用节点工作流串起文生图、图生视频、拆帧的流水线
- 通过 MCP/REST API 让 Claude Code、Cursor 等 agent 驱动批量生成任务

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3:  Một ứng dụng desktop để tạo hàng loạt ảnh &amp; video trên mọi nền tảng AI lớn - Google Flow (Veo 3.1, Omni Flash, 
> L90: - **Mọi trình tạo lớn, trong một ứng dụng** - Google Flow (ảnh + video), Google Vids, Google Pics, GPT Image, Meta 
> L97: - **Nâng Cấp Ảnh** ngay trên máy và **MCP & REST API** cho tự động hoá.

## 星数曲线

```mermaid
xychart-beta
    title "duckmartians/G-Labs-Studio 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 25 --> 40
    line [26, 32, 35, 37, 38, 39, 39]
```

2026-12-06 26 → 2026-12-25 39（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bc3ee7c904e3` · [字段定义](../../DATASET.md)*
