# chiphoton/DeepSeek-Harness-Video-Director

⭐ 73 · JavaScript · MIT · 推送 2026-11-07 · [GitHub](https://github.com/chiphoton/DeepSeek-Harness-Video-Director) · 个人维护 · 中文 README

**DeepSeek Harness 的节点画布视频生成编排插件**

为 DeepSeek Harness 提供的可视化节点式视频制作插件：将脚本、提示词、图像、音频、视频生成为可连接的画布图（vd-node/vd-workflow），内置图像、H3 视频、H3 音频与提示词增强工作流。支持混合 Ollama、OpenAI 兼容端点、Codex Plan 与 ComfyUI 后端，项目级管理会话、任务与资产，任务队列支持断线重试、取消与可移植导出。安装需 Git、Node.js、pnpm 与已装的 dsh CLI，从源码构建后以 dsh plugin 命令装入 web profile；不静默安装模型或外部服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无限画布上连接文本/图像/音频/视频生成节点，内置多套开箱工作流
- 同一项目混合 Ollama、OpenAI 兼容端点、Codex Plan 与 ComfyUI 后端
- 全本地部署路径：Ollama + ComfyUI，支持 Qwen3.8-27B 与 MiniMax-H3 流水线
- 任务队列持久化：SSH 隧道断线自动退避重试，主机重启后按序恢复排队快照

## 适用场景

- 在本地机器上搭建脚本到成片的视频生成流水线
- 用画布把提示词增强、视频与音频生成节点串联执行
- 为 DeepSeek Harness 侧边栏扩展多媒体制作能力

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L18: DeepSeek-Harness Video-Director is a video-production plugin built for DeepSeek Harness. It turns script, image, au
> L22: We call canvas elements **vd-nodes** and the overall canvas graph a **vd-workflow**. A ComfyUI-backed vd-node execu
> L83: You only need one working provider to begin. Video-Director does not silently install models, ComfyUI custom-node p

## 星数曲线

```mermaid
xychart-beta
    title "chiphoton/DeepSeek-Harness-Video-Director 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-22", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 64 --> 75
    line [66, 67, 68, 65, 69, 70, 71, 72, 73, 74, 72, 73, 73]
```

2026-10-29 66 → 2026-12-01 73（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `7ebbcd835e00` · [字段定义](../../DATASET.md)*
