# huchukato/ForgeHub

⭐ 12 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/huchukato/ForgeHub) · 个人维护

**桌面端编排 ComfyUI 工作流跑 Runpod Serverless 的应用**

面向使用 Runpod Serverless 端点跑 ComfyUI 工作流的用户：提供参数表单、480+ 内置通配符管理器、批量执行（×N 客户端排队）、作业队列与输出画廊；附带基于 ffmpeg 的视频剪辑器与图层式图像编辑器（生成式填充/局部重绘/背景移除），以及 EPUB/PDF 转 M4B 有声书流程。后端与前端打包分发（dmg/exe/AppImage/deb），自更新；从源码运行需 Node.js，脚本用 uv 安装后端并构建前端。作业均在 RunPod 端点执行并按 GPU 时价计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后端打包分发，桌面安装后无需额外安装
- 480+ 内置通配符与覆盖层机制，支持实时编辑与 AI 扩展
- 内置视频剪辑器（时间线/裁剪/ffmpeg 导出）与图层图像编辑器
- 暴露 MCP 端点，供 MCP 客户端列出工作流、提交作业、审查输出

## 适用场景

- 在 Runpod Serverless 上批量提交带通配符扩展的 ComfyUI 生成任务
- 把生成的视频/图片在本地剪辑后再送回工作流重新生成
- 把 EPUB/PDF 有声书化并导出分章 M4B
- 让 MCP 客户端代为管理工作流提交与输出审查

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L12: A desktop app for orchestrating ComfyUI workflows on **Runpod Serverless** endpoints — wildcard prompts with a full
> L102: Jobs always run on a RunPod serverless endpoint: `/run` → `/status` poll → base64 output saved to `data/storage` a
> L116: The backend exposes a Model Context Protocol endpoint at **`http://localhost:8484/mcp`** (streamable HTTP) — any M

## 星数曲线

```mermaid
xychart-beta
    title "huchukato/ForgeHub 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [3, 4, 11, 12, 12]
```

2026-10-29 3 → 2027-01-02 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a8ee273a8362` · [字段定义](../../DATASET.md)*
