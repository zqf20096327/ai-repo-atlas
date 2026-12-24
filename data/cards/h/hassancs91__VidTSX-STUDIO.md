# hassancs91/VidTSX-STUDIO

⭐ 22 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/hassancs91/VidTSX-STUDIO) · [官网](https://vidtsx.com) · 个人维护

**Windows 本地优先 AI 视频工作室：助手剪辑与生成动效**

面向 Windows 的桌面应用（Electron + React + Remotion），包含四个模块：AI 辅助剪辑口播视频（转写、静音/口误自动切除、逐卡确认的助手操作）、TSX Creator（提示词或模板生成 Remotion 动效组件）、Agents 与 Flows（四个内置 agent、六个节点式流程）、图像/视频生成与转写。模型接入采取 BYOK：云 API 用自带密钥，图像/视频/转写/3D 亦可经本地运行时完全离线。仅发布 Windows x64 安装包，其余平台需源码构建；安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 剪辑助手：一次提示完成转写、剪切、TSX 镜头、字幕与导出排队，变更以卡片形式可接受/拒绝
- TSX Creator 由提示词生成 Remotion TSX 组件，支持 2D/3D(three.js)/物理，带实时预览与 Monaco 编辑器
- 本地生成：SD/SDXL/SD3/FLUX 经 sd-cli（CUDA/Vulkan 构建）离线运行，whisper.cpp 本地转写
- 本地 API 与 MCP server（127.0.0.1，默认关闭）供脚本与 Claude Code 提交渲染任务

## 适用场景

- 剪辑口播视频：自动去静音口误并生成配图镜头
- 用提示词生成开场动画、社媒短视频等动效
- 用自己的云密钥或本地模型批量生成图像与视频
- 将音视频文件转写为 SRT/VTT 字幕

## 场景标签

`视频生成` `语音识别` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3:  A free app that edits your talking-head videos with an AI assistant and makes motion graphics, images and video cli
> L29: No account and no middleman servers. Bring your own API keys, or use the local models and the Claude subscription y
> L81: - **Local open-source models** — run SD 1.5 / SDXL / SD3 / FLUX (GGUF) fully on-device via `sd-cli`, which the app 

## 星数曲线

```mermaid
xychart-beta
    title "hassancs91/VidTSX-STUDIO 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10 --> 23
    line [11, 12, 15, 16, 20, 22, 22]
```

2026-12-17 11 → 2026-12-24 22（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ee14c56fd384` · [字段定义](../../DATASET.md)*
