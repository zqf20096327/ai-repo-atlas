# PotionUI/PotionUI

⭐ 69 · Python · GPL-3.0 · 推送 2026-11-24 · [GitHub](https://github.com/PotionUI/PotionUI) · [官网](https://potionui.com) · 组织维护

**自托管多用户图像/视频/音乐生成工作室，跑在自己的 GPU 上**

自托管生成应用：在本地 NVIDIA GPU 上运行 SDXL、Flux、Wan、LTX、Qwen-Image、MiniMax、YuE2 等模型生成图像、视频与音乐。面向把生成服务交给团队/家庭多人共用的场景：每个用户有自己的登录、预设与限额，管理面板覆盖用户、分组、后端与备份。界面为表单而非节点图，支持 ComfyUI 工作流导入为预设、MCP 客户端驱动（写操作需批准）、以及无 GPU 时 dispatch 到远程 worker。平台为 Linux/Windows x86_64，处于 beta 阶段。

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

- 多用户登录、分组与每用户预设和模型访问控制
- 表单式界面，ComfyUI 工作流可导入为预设
- 每用户 MCP token，Claude Desktop 等 MCP 客户端可驱动实例
- 模型权重不随软件分发，按需下载且各受其自身许可约束

## 适用场景

- 团队或家庭共用一台 GPU 集中生成图像/视频/音乐
- 通过 Claude Desktop 或 MCP 客户端程序化驱动生成流程
- 导入既有 ComfyUI 工作流并转为表单预设

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L46: PotionUI is a self-hosted app for generating images, video and music with your own GPU, built to be shared: every p
> L21: Run Krea-2, Anima, SDXL, Flux, Wan, LTX, Qwen-Image, MiniMax and YuE2 on one box — then give your team, your househ
> L100: No model weights ship with PotionUI. Models download at your request, each under its own license. See Models and l

## 星数曲线

```mermaid
xychart-beta
    title "PotionUI/PotionUI 星数(近 16 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 45 --> 71
    line [49, 51, 52, 54, 47, 56, 57, 59, 61, 62, 63, 65, 66, 68, 69, 69]
```

2026-10-28 49 → 2026-11-30 69（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d8bfe2b45ee0` · [字段定义](../../DATASET.md)*
