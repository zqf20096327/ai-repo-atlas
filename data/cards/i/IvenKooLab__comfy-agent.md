# IvenKooLab/comfy-agent

⭐ 38 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/IvenKooLab/comfy-agent) · [官网](https://github.com/IvenKooLab/comfy-agent/releases/latest) · 个人维护 · 中文 README

**面向短剧创作者的 ComfyUI 创作台：提示词、工作流、任务与成片一站式操作**

ComfyAgent 是一个连接 ComfyUI 的创作台，提供浏览器版与 Windows 桌面版，覆盖 12 个功能页：提示词编写与中译英、工作流编辑与模板库（ComfyUI 官方模板载入）、模型一键下载与分类管理、任务队列与重试、分镜排队、出片前检查、成片拼接与字幕烧入等。生成本身由用户连接的 ComfyUI 执行（本机显卡或云端 GPU），本产品负责任务提交、进度跟踪与素材管理；后端浏览器模式仅用 Python 标准库，桌面模式需 pywebview 等三个包，本地音视频处理依赖 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器版后端零第三方依赖（纯 Python 标准库），安装包 40MB
- 连接本机或云端 ComfyUI 执行生成，无独立显卡也可用云端创作
- 分镜排队拆分集脚本为镜头清单，支持尾帧续拍与首尾帧指定
- 提供 MCP 接口，外部客户端可查询任务和提交生成

## 适用场景

- 在本地窗口里用 ComfyUI 工作流批量生成短剧图片和视频
- 无独显时通过 SSH 隧道用云端 GPU 出片并回传下载
- 管理角色 LoRA、风格预设与生成素材画廊
- 通过 MCP 让外部客户端调用任务查询与生成提交

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: ComfyAgent 是支持 Windows、macOS（含 Apple 芯片）、Linux 及 ARM 设备的 ComfyUI 创作台（提供浏览器版与 Windows 桌面版）。你可以在同一个窗口里写提示词、选择工作流、提交任务
> L26: 2. 在**创作**页选择图片或视频，选一个已在目标机器上跑通的工作流和对应模型，输入提示词并生成。
> L46: - 🎨 **图片与视频**可选 Flux、MOSS-Image、FLUX 3 Klein 和 MiniMax H3 等工作流，搭配风格预设、角色和随机种子。视频时长、分辨率和音频由工作流决定。

## 星数曲线

```mermaid
xychart-beta
    title "IvenKooLab/comfy-agent 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-12", "2026-12-20", "2026-12-24"]
    y-axis "stars" 33 --> 39
    line [34, 35, 36, 37, 38, 38]
```

2026-11-25 34 → 2026-12-24 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d38d5b85d166` · [字段定义](../../DATASET.md)*
