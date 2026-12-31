# iramarfalcao/gpu-free-serve

⭐ 11 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/iramarfalcao/gpu-free-serve) · 个人维护

**在免费 Colab/Kaggle GPU 上运行开源 LLM，本地经 OpenAI 兼容端点调用**

通过 Colab/Kaggle notebook 在云端 GPU 上以 vLLM 或 Ollama 启动开源模型，前置 API-key 网关并经 cloudflared/ngrok 隧道暴露公网地址；本地 stdlib-only Python 客户端 gpufree 通过 GitHub Gist 发现端点，并重暴露为 127.0.0.1:8787 的 OpenAI 兼容 API。模型目录由 models.yaml 配置，默认 Qwen3.8-27B Q4 跑在 Colab L4，免费 T4 上限约 7-32B 4-bit 模型。面向个人交互式使用，明确声明不适合生产流量，会话受平台空闲/时长限制约束。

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

- 双引擎支持：vLLM（Hugging Face 模型）与 Ollama（GGUF）
- 经 GitHub 秘密 Gist 的端点发现与本地反向代理注入密钥
- CLI 含 connect/status/models/chat/proxy/ui 等 8 个子命令
- 提供 T4 显存限制的自动回退与 dtype 处理

## 适用场景

- 不购买 GPU 或推理 API，在免费算力上试用开源模型
- 把编码模型接入编辑器做代码补全与辅助
- 针对 OpenAI 风格端点做本地原型开发

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Serve open LLMs on Google Colab and Kaggle GPUs and call them from your own machine through an OpenAI-compatible API
> L12: A Colab/Kaggle notebook starts a model with vLLM or Ollama, puts an API-key gateway in front of it and opens a publ
> L16: It lets you run the default Qwen3.8-27B Q4 on a Colab L4, 7B-class models on a free T4 (and, on Kaggle, up to ~32B 

## 星数曲线

```mermaid
xychart-beta
    title "iramarfalcao/gpu-free-serve 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 12
    line [3, 4, 10, 11, 11]
```

2026-10-28 3 → 2026-12-31 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `01c5590f681a` · [字段定义](../../DATASET.md)*
