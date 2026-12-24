# PotionUI/PotionUI

⭐ 76 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/PotionUI/PotionUI) · [官网](https://potionui.com) · 个人维护

**自托管 GPU 图像/视频/音乐生成工作室，多用户共享**

自托管在自有 NVIDIA GPU 上的生成工作室：一个界面运行图像（SDXL、Flux、Qwen-Image、Krea-2）、视频（Wan、LTX、MiniMax-H3）、音乐（MiniMax-Music3、YuE2）与 3D 等模型家族，表单化操作而非节点图，渲染实时预览。面向需要共享 GPU 的团队或家庭：每个用户有独立登录、预设与限额，配管理面板。通过 MCP 令牌可由 Claude Desktop 等客户端驱动。模型权重不随软件分发，按需下载且各有许可。当前为 beta 版，支持 Linux/Windows，可用 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多用户账号体系：per-user 登录、预设、模型访问与限额
- 通过 MCP 令牌由 Claude Desktop 等客户端驱动，写操作需用户批准
- Video Director 分段编排镜头；ComfyUI 工作流可导入为预设
- 生成历史带完整参数存档，支持标签、搜索与集合管理

## 适用场景

- 团队或家庭共用一块 GPU 跑多种生成模型
- 用 MCP 客户端把生成交给 agent 自动化操作
- 不用节点图，直接选模型出图、做视频和音乐

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L21: Run Krea-2, Anima, SDXL, Flux, Wan, LTX, Qwen-Image, MiniMax and YuE2 on one box — then give your team, your househ
> L46: PotionUI is a self-hosted app for generating images, video and music with your own GPU, built to be shared: every p

## 星数曲线

```mermaid
xychart-beta
    title "PotionUI/PotionUI 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 65 --> 78
    line [66, 68, 69, 71, 72, 75, 76, 77, 76, 76]
```

2026-11-25 66 → 2026-12-24 76（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1f95bc6022ce` · [字段定义](../../DATASET.md)*
