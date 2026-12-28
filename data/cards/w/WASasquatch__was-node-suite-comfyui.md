# WASasquatch/was-node-suite-comfyui

⭐ 1,935 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/WASasquatch/was-node-suite-comfyui) · 个人维护

**面向 ComfyUI 用户的 954 节点套件，覆盖图像视频生成编辑与 LLM 工作流**

为 ComfyUI 提供的节点套件（v3，954 个节点，205 个示例工作流），功能覆盖程序化数学函数、图像生成与编辑、胶片与 HDR 调色、蒙版与主体分割、MiniMax H3/Kandinsky 6 视频、Three.js 3D 场景、文本与提示词工具，以及本地与托管语言模型节点（索引、检索、聊天、agent）。通过 git clone 或 Open Manager 安装，要求 ComfyUI 0.14.0+ 与 Python 3.10+；默认不安装额外包，五个可选组（llm、vector_stores 等）需手动开启。托管服务通过环境变量读取 API key，工作流文件不携带密钥。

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

- 954 个节点与 205 个示例工作流，MIT 许可
- 本地模型节点支持 GGUF、Hugging Face 文件夹与已加载的 Qwen3/Gemma
- 托管 LLM 节点接入 OpenAI、Anthropic、Gemini、DeepSeek 等服务，密钥经环境变量读取
- 文件访问走 allowlist 校验，默认无出站请求与运行时安装

## 适用场景

- 在 ComfyUI 中完成从提示词、生成、编辑到调色输出的完整流程
- 用节点图构建带检索、记忆与工具的语言模型 agent
- 分段时间生成长视频并配乐混音
- 批量处理图像、制作 LUT 与训练集标注检查

## 场景标签

`图像生成` `图像视频处理` `视频生成` `RAG` · 领域:内容生成

## 证据(README 行号)

> L5: **954 nodes for ComfyUI. Image, video, 3D, language models and the plumbing between them.**
> L88: ## **Runs natively through ComfyUI**. No wrappers. _No Diffusers._
> L147: |Servers on your machine|Ollama · LM Studio · vLLM · llama.cpp server, plus any OpenAI-compatible endpoint in `con

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/was-node-suite-comfyui 星数(近 20 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1902 --> 1938
    line [1905, 1906, 1905, 1908, 1910, 1912, 1918, 1916, 1917, 1918, 1919, 1921, 1922, 1924, 1926, 1928, 1929, 1932, 1935, 1935]
```

2026-11-29 1,905 → 2026-12-28 1,935（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6027b166c2fa` · [字段定义](../../DATASET.md)*
