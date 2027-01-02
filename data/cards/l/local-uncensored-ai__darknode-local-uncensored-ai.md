# local-uncensored-ai/darknode-local-uncensored-ai

⭐ 106 · HTML · MIT · 推送 2026-11-28 · [GitHub](https://github.com/local-uncensored-ai/darknode-local-uncensored-ai) · 个人维护

**本地运行的未审查 AI 代理：生成文本、图像与短视频**

DarkNode 是一个完全本地运行的 AI 代理，加载 Llama-3-8B-Uncensored（GGUF Q4_K_M 量化）模型，在用户硬件上生成文本、图像（最高 1024x1024）与短视频（3-5 秒），声明无内容过滤与 RLHF 对齐，允许 NSFW/18+ 内容。模块包括聊天/角色扮演终端、Stable Diffusion 图像管线、时间扩散视频渲染，以及可执行代码、浏览文件、将本地 PDF/代码索引入 ChromaDB 向量库的 Agent 与 RAG。数据经 SQLite 本地存储，声明零网络请求。提供 Windows 与 Linux 版本，macOS 处于 beta。Free 与 Pro 层级在图像分辨率与视频时长上有限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Llama-3-8B-Uncensored（GGUF Q4_K_M），128k 上下文窗口
- 集成 Stable Diffusion 图像生成与本地时间扩散视频生成，安全检查器默认关闭
- 自治 Agent 支持执行代码、浏览文件与本地 RAG（ChromaDB 向量库）
- 100% 本地运行，声明零遥测与零网络请求

## 适用场景

- 离线环境下进行无过滤的文本与故事生成
- 本地生成 NSFW 图像与短视频内容
- 用本地 Agent 自动化任务并索引分析本地 PDF 与代码库

## 场景标签

`图像生成` `视频生成` `RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L19: > 🧠 **DarkNode** is a fully local AI agent that runs entirely on your personal computer. It generates text, images,
> L23: DarkNode replaces cloud-based AI services (ChatGPT, Midjourney, etc.) with a single, powerful local interface. It c
> L113: |**Model**|Llama-3-8B-Uncensored (GGUF Q4_K_M)|

## 星数曲线

```mermaid
xychart-beta
    title "local-uncensored-ai/darknode-local-uncensored-ai 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18 --> 107
    line [25, 28, 30, 35, 37, 43, 45, 48, 50, 52, 57, 65, 69, 70, 69, 71, 72, 74, 91, 96, 100, 100]
```

2026-12-04 25 → 2027-01-02 100（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `4b6542658013` · [字段定义](../../DATASET.md)*
