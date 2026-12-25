# benjiyaya/Calliope

⭐ 335 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/benjiyaya/Calliope) · 个人维护

**本地优先的故事转视频工作室：连接自建 ComfyUI 生成影片**

Calliope 是一个本地运行的故事转视频工作室：用户输入故事想法，系统生成含节拍、角色、地点的故事线，撰写逐场景剧本并拆分为镜头片段，通过驱动用户自己的 ComfyUI 安装逐片段生成视频，最后用 ffmpeg 拼接、交叉淡入与响度归一化导出成片。项目数据存于 SQLite、媒体存于本地文件夹。依赖 Python 3.11+、Node.js、运行中的 ComfyUI 与 OpenAI 兼容 LLM 端点。提供时间线剪辑器、3D 分镜预览，以及通过工具操作全流程的对话式生产 Agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从故事线、剧本、镜头拆分到逐片段视频生成的四阶段流水线
- 通过 Comfy SDK 驱动用户自装的 ComfyUI，任务队列可配置并发/轮询/重试
- 时间线剪辑器支持裁剪、变速、转场、配音/BGM/字幕并经 ffmpeg 渲染导出
- 对话式 Agent 按角色分配 LLM，经沙盒工作区与数据库校验操作项目

## 适用场景

- 把一个故事想法本地生成为带转场和字幕的成片
- 在时间线上对自动拼接的剪辑做修剪、调色和配乐后再导出
- 用自建 ComfyUI 工作流为角色和场景批量生成参考图
- 通过对话让生产 Agent 代为执行创建项目、写剧本、排队渲染等操作

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Calliope is a local-first story-to-video studio. You type a story idea; Calliope drafts a storyline with beats, char
> L26: - An OpenAI-compatible LLM endpoint — local (LM Studio, Ollama, etc.) or hosted
> L95: - **Video:** each clip gets rendered by a **Generate** pass that queues a job on ComfyUI with the right prompt and 

## 星数曲线

```mermaid
xychart-beta
    title "benjiyaya/Calliope 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 312 --> 337
    line [314, 315, 317, 320, 319, 321, 324, 326, 327, 328, 329, 330, 331, 332, 335, 335]
```

2026-11-26 314 → 2026-12-25 335（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `246bbe9034b0` · [字段定义](../../DATASET.md)*
