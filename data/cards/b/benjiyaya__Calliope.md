# benjiyaya/Calliope

⭐ 340 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/benjiyaya/Calliope) · 个人维护 · 中文 README

**本地优先的故事转视频工作室：编排 ComfyUI 生成并剪辑成片**

Calliope 是运行在本地机器上的故事转视频流水线：输入故事构思后，由 LLM agent 起草故事线（节拍/角色/场景）、生成逐场景剧本、拆分为镜头片段，并驱动用户自己的 ComfyUI 逐片段生成视频；随后用 ffmpeg 拼接、加叠化转场并做响度归一化导出成片。项目数据存 SQLite，媒体存本地文件夹，仅 LLM 端点可指向外部。另提供 Agent 聊天界面（按角色分配模型）、时间线剪辑器、3D 场景预览与自由生成 Playground。需自备 Python 3.11+、Node.js 18+、ComfyUI 及 ffmpeg。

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

- 故事→剧本→镜头拆分→逐片段视频生成→成片导出的完整流水线
- 通过 Comfy SDK 调用用户自有的 ComfyUI 工作流，队列并发/轮询/重试可调
- 聊天驱动的 Agent 界面：按角色分配 LLM，写入经数据库校验，渲染返回审阅卡
- 时间线剪辑器支持裁剪/变速/转场/字幕/配乐，ffmpeg 导出含响度归一化

## 适用场景

- 把一个故事构思批量生成为带转场的完整短片
- 在本地 ComfyUI 工作流上批量产出角色/场景参考图与视频片段
- 通过对话让 Agent 代为创建项目、写剧本、排队渲染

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
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 315 --> 339
    line [317, 320, 319, 321, 324, 326, 327, 328, 329, 330, 331, 332, 335, 336, 337, 337]
```

2026-12-03 317 → 2027-01-02 337（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `a146f76b8564` · [字段定义](../../DATASET.md)*
