# DaniyalBaluwala/loft

⭐ 17 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/DaniyalBaluwala/loft) · 个人维护

**本地 LLM 长对话的 SSD 内存管理代理服务器**

作为 Ollama 兼容 API 的前置服务器运行（监听 :11435），将长对话内容以 32-token 块存入 SSD，RAM 中仅保留首尾 token 与小型词索引（约 40 字节/token），使内存随对话增长保持平稳。提供 proxy 模式（置于已有后端之前）与 native 模式（用 PyTorch 直接运行 HuggingFace 模型）。附带终端聊天界面，支持 /load、/compare 等命令；可选 nomic-embed-text 做语义检索。目前仅在 16GB M2 MacBook Air 上用 Qwen3-1.7B 做过基准，Linux/CUDA 数字缺失。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ollama 兼容 drop-in 服务器，客户端指向 :11435 即可使用
- 对话存 SSD，RAM 中仅保留索引（约 1.1 MB/30k token）
- 可选本地嵌入模型做语义检索，词与含义排序融合
- 支持 llama.cpp、LM Studio、vLLM、Colibri 作为后端

## 适用场景

- 在 16GB 内存笔记本上跑长对话本地 LLM
- 让已有 Ollama 客户端/应用无修改接入
- 在终端直接与本地模型聊天并加载长文件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: Loft works with models you already have. It is a drop-in server for anything that talks to
> L18: loft serve --ollama qwen3:8b        # Loft listens on :11435 and uses your Ollama underneath
> L152: scheduler** serves both chat memory and MoE weight streaming; and it all runs as a **drop-in for the

## 星数曲线

```mermaid
xychart-beta
    title "DaniyalBaluwala/loft 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-11"]
    y-axis "stars" 10 --> 18
    line [11, 16, 17, 17]
```

2026-12-03 11 → 2026-12-11 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `7dfa57982ef0` · [字段定义](../../DATASET.md)*
