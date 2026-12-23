# guaardvark/guaardvark

⭐ 429 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管本地 AI 工作室：在你的 GPU 上聊天、生成与训练**

以 Docker/脚本在本机 GPU 上运行的一体化 AI 工作室：本地 RAG（pgvector，混合检索+交叉编码器重排+页面级引用）、屏幕/浏览器 agent、并行编码 agent 集群、15 个本地视频模型与多类图像/音乐/语音生成、LoRA 训练，并内置 MCP 服务器与 31 个 agent 技能供 Claude Code、Cursor 等编码 agent 驱动。按硬件分档标注可用功能：无 GPU 仅聊天/RAG/MCP，16 GB NVIDIA 可跑全部图像与多数视频模型。默认无遥测，出站通道集中在 egress.json 声明。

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

- 本地 RAG：关键词+向量融合检索、交叉编码器重排、引用到页码
- 内置 MCP 服务器（50+ 工具）与 31 个 agent skills，可被外部编码 agent 调用
- 15 个本地视频模型（Wan 2.2、LTX、HunyuanVideo、CogVideoX 等）与多款图像模型
- GPU 编排器按任务分配 VRAM，支持 NVIDIA 与 AMD ROCm

## 适用场景

- 在本地 GPU 上与自己的文档问答并要求可溯源引用
- 让 Claude Code/Cursor 以自然语言调用本机图像、视频、音乐生成流程
- 用几张参考照片训练角色 LoRA 并跨图像/视频保持一致性
- 让屏幕 agent 在独立桌面与浏览器中执行任务

## 场景标签

`RAG` `图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L26: - **It runs on your machine.** Language models, retrieval, agents and every generator run on your own hardware, thr
> L74: - **Chat with your own files.** Local RAG on pgvector: keyword and vector search fused per query, cross-encoder rer

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 347 --> 436
    line [354, 356, 362, 365, 367, 370, 373, 377, 381, 382, 386, 388, 395, 402, 403, 406, 411, 412, 414, 421, 424, 427, 429, 429]
```

2026-11-24 354 → 2026-12-23 429（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b0d5d2a3d9b9` · [字段定义](../../DATASET.md)*
