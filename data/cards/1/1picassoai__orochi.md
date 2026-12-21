# 1picassoai/orochi

⭐ 20 · C++ · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/1picassoai/orochi) · [官网](https://orochi.juvina.ai) · 个人维护 · 中文 README

**在 8 GB 单显卡上运行大型稠密与 MoE 模型的本地推理引擎**

纯 C++17 + Vulkan 1.2 编写的 LLM 推理引擎，单个二进制约 958 KB，不依赖 CUDA、Python 或 PyTorch。针对标准 Hugging Face safetensors 权重，首次运行自动探测 GPU 显存与带宽、识别 Dense/MoE 架构、流式打包并缓存 .oro 文件后启动服务；提供 Web 聊天界面、OpenAI 兼容的 /v1/chat/completions 端点，以及 /v1/decisions 单次前向的工具路由/评分/注入防护 API，可接入 CrewAI、LangGraph 等 agent 循环。当前支持 Linux x86_64，支持 NVIDIA/AMD/Intel 的 Vulkan 1.2 GPU；完整安装说明在 INSTALL.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 958 KB 单二进制，纯 Vulkan 1.2 运行，0% CUDA / Python / PyTorch
- Dual-Brain GPU + 主机内存执行，在 8 GB 显存加载 55.6 GB 稠密与 72 GB 级 MoE 权重
- OpenAI 兼容 /v1/chat/completions 与 /v1/decisions 决策路由 API
- 模型无关：直接读取标准 Hugging Face safetensors，无需定制上传

## 适用场景

- 在 8 GB 显存的消费级显卡上本地运行 27B/35B 级模型
- 为 Cursor、Cline、Codex 等客户端提供本地 OpenAI 兼容端点
- 在本地为 agent 循环做工具路由与提示注入防护
- 在 AMD/Intel Vulkan GPU 上运行 LLM 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11:  Run 55 GB+ Full Dense &amp; 72 GB MoE frontier models on a single 8 GB GPU — Pure C++17 + Vulkan 1.2 (0% CUDA, 0% 
> L13:  A single 958 KB native binary (<code>393 KB</code> <code>.tar.gz</code>) with built-in GPU probing, on-the-fly str
> L46: 4. **Starts Serving Immediately** — launches both the local **Web Chat UI** (`http://127.0.0.1:8080`) and **OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "1picassoai/orochi 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4 --> 21
    line [5, 13, 15, 20]
```

2026-12-18 5 → 2026-12-21 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8ee87e6609ca` · [字段定义](../../DATASET.md)*
