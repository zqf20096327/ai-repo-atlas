# PotionUI/PotionUI

⭐ 77 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/PotionUI/PotionUI) · [官网](https://potionui.com) · 个人维护

**自托管多用户 AI 生成工作室：单 GPU 上生成图像/视频/音乐**

在自有 NVIDIA GPU 上运行的开源自托管应用，提供图像、视频与音乐的生成和编辑，支持 SDXL、Flux、Wan、LTX、Qwen-Image、MiniMax、YuE2、TRELLIS.2 等模型家族。面向需要把生成能力分享给团队或家庭的用户：每个成员拥有独立登录、预设与用量限制，并提供管理面板、历史库、Video Director 分段编排与提示词工具。不内置节点图编辑器；模型权重不随分发，按需下载并受各自许可约束。当前为 Beta 0.4.0，提供 Linux/Windows 源码脚本与 Docker 两种部署途径。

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

- 单机承载图像/视频/音乐/3D 多类模型，多用户账户与每用户限制
- 通过 MCP 令牌让 Claude Desktop 等 MCP 客户端驱动实例，写操作需人工批准
- Video Director 以分段链式镜头组合视频，替代单一长提示
- ComfyUI 工作流可导入为预设表单

## 适用场景

- 给团队或家庭成员各自账号，共享一台 GPU 的生成能力
- 在本地生成图像、视频与音乐并统一管理历史与预设
- 通过 MCP 客户端以对话方式操作自己的生成实例

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L46: PotionUI is a self-hosted app for generating images, video and music with your own GPU, built to be shared: every p
> L21: Run Krea-2, Anima, SDXL, Flux, Wan, LTX, Qwen-Image, MiniMax and YuE2 on one box — then give your team, your househ

## 星数曲线

```mermaid
xychart-beta
    title "PotionUI/PotionUI 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 64 --> 78
    line [65, 66, 68, 69, 71, 72, 75, 76, 77, 77]
```

2026-11-21 65 → 2026-12-20 77（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `27bb74cc24bc` · [字段定义](../../DATASET.md)*
