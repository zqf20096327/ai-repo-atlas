# idark7/qwenup

⭐ 5 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/idark7/qwenup) · [官网](https://sudipta.uk/qwenup/) · 个人维护

**本地运行 Qwen 模型的配置面板：一键接入编码 Agent**

一个本地仪表盘应用，用 llama.cpp 运行 Qwen4 GGUF 模型：用户以滑块逐层分配 GPU/CPU 显存占用、设置最大 1M token 的上下文并选择量化版本，加载前显示实时内存预估。安装器检测硬件并推荐对应的 llama.cpp 构建（Metal/CUDA/ROCm/Vulkan/CPU），下载模型时支持分片断点续传与 SHA-256 校验，并向 Claude Code、Codex 等 OpenAI 兼容客户端注入统一的模型 ID。要求 Python 3.10+ 与单独下载的 llama.cpp 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐层滑块分配专家层到 GPU 或 CPU，实时内存预估先行显示
- 硬件检测后推荐匹配的 llama.cpp 构建（Metal/CUDA/ROCm/Vulkan/SYCL 等）
- 模型下载支持暂停/续传与 SHA-256 校验，可配 mmproj 启用图像
- 提供统一模型 ID 并自动同步编码 Agent 的设置

## 适用场景

- 在个人 Mac/PC 上按显存预算本地运行 Qwen4 模型
- 为 Claude Code、Codex 等编码 Agent 提供本地模型后端
- 低内存机器上寻找能装下的模型变体
- 管理 Hugging Face 上 GGUF 模型的下载与版本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L30: QwenUp checks what your machine can handle, downloads a Qwen4 model that fits, runs it with llama.cpp, and connects
> L76: 2. **How Qwen4 will run.** It recommends the right llama.cpp build for your hardware and lets you pick another:
> L40: |**Use it with your agents**|Gives you one stable API model ID (`qwen4-mod`) and sets up your coding agents for you

## 星数曲线

```mermaid
xychart-beta
    title "idark7/qwenup 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-10 5 → 2026-12-11 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `dea7acce4bfc` · [字段定义](../../DATASET.md)*
