# WASasquatch/was-node-suite-comfyui

⭐ 1,935 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**为 ComfyUI 用户提供 920 节点的图像/视频/LLM 工作流套件**

面向 ComfyUI 用户的节点扩展包，自 2023 年起以 MIT 许可发布，包含 920 个节点与 195 个示例工作流。功能覆盖程序化生成、图像生成与编辑、色彩分级与 HDR、蒙版处理、视频生成与修复、3D 场景、文档处理，以及基于 Llama-Index 的本地/托管语言模型接入与 agent 构建。默认仅需 clone，无可选组时安装零额外包、不发网络请求；托管 API 密钥经环境变量读取而非写入工作流文件。需 ComfyUI 0.14.0+ 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 920 个节点与 195 个示例工作流，覆盖图像、视频、3D、语言模型
- 本地与托管 LLM 接入，含 Ollama/vLLM/llama.cpp 等本地服务端
- 默认零安装零网络请求，文件访问经白名单检查
- MIT 许可，自 2023 年超百万次下载

## 适用场景

- 在 ComfyUI 内一站式完成从提示词到生成、编辑、调色、出片的流程
- 用节点图搭建带检索与记忆的本地 LLM 聊天与 agent 工作流
- 对生成视频做分段剪辑、上采样与配乐合成
- 为训练集批量生成并校对带字幕的数据集

## 场景标签

`图像生成` `视频生成` `图像视频处理` `RAG` · 领域:内容生成

## 证据(README 行号)

> L5: **920 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L73: Local and hosted models, documents, indexes, retrieval, chat, memory, tools and agents.
> L84: ## **Runs natively through ComfyUI**. No wrappers. _No Diffusers._

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1902 --> 1938
    line [1905, 1906, 1905, 1908, 1910, 1912, 1918, 1916, 1917, 1918, 1919, 1921, 1922, 1924, 1926, 1928, 1929, 1932, 1935]
```

2026-11-28 1,905 → 2026-12-27 1,935（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3e701e444bd6` · [字段定义](../../DATASET.md)*
