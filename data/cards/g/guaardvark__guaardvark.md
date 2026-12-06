# guaardvark/guaardvark

⭐ 388 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管本地 AI 工作室：文件问答、桌面 agent 与媒体生成**

一个自托管在本机 GPU 上的 AI 工作室：基于 pgvector 的本地 RAG 文件问答（混合检索、交叉编码器重排、来源引用）、控制真实 Ubuntu 桌面与浏览器的屏幕 agent、各自运行于独立 git worktree 的并行编码 agent 集群、LoRA 训练、本地视频/图像/音乐/语音生成，以及可接入 Claude Code、Cursor 等 agent 的 MCP 服务器。通过 Ollama 与 ComfyUI 运行模型，无云 API key 与遥测，出站路径集中在 egress.json 声明。Linux 一键脚本安装，另支持 WSL2、Docker、Apple Silicon 与 PyPI CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 RAG：关键词+向量融合检索、重排序与来源引用
- 屏幕 agent 在隔离的 Ubuntu 桌面上以视觉模型闭环操作
- 15 个本地视频模型与多系列图像模型的本地生成
- 内置 MCP 服务器与 16 个 agent 技能供外部 agent 调用

## 适用场景

- 在本机 GPU 上与自己的文档问答并获得可溯源引用
- 让 agent 在隔离桌面与浏览器中自动完成操作任务
- 本地训练角色 LoRA 并生成图像与视频
- 通过 MCP 让 Claude Code 等编码 agent 驱动媒体生成流程

## 场景标签

`GUI 自动化` `编码 Agent` `图像生成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L20: - **It runs on your machine.** Language models, retrieval, agents and every generator run on your own hardware, thr
> L55: - **Video generation.** 15 local video models across six families (Wan 2.2, LTX, HunyuanVideo, CogVideoX, PAN 2, an

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 272 --> 398
    line [282, 308, 313, 317, 320, 321, 325, 330, 331, 339, 352, 354, 356, 362, 365, 367, 370, 373, 377, 381, 382, 386, 388]
```

2026-11-06 282 → 2026-12-06 388（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2e84e28c5866` · [字段定义](../../DATASET.md)*
