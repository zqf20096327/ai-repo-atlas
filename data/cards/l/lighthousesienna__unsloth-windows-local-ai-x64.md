# lighthousesienna/unsloth-windows-local-ai-x64

⭐ 169 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/lighthousesienna/unsloth-windows-local-ai-x64) · 个人维护

**Windows x64 免安装版本地 AI 运行环境（CUDA/FP8/GGUF 打包）**

面向 Windows 10/11 x64 的预配置独立分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声称免安装、无需全局 Python 环境或手动 C++ wheel 编译。提供一键启动的本地浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与工作流 JSON 存放在单一便携目录。通过 Release 页面的安装命令或下载 .zip 解压使用；声称针对 8–24GB 显存的 NVIDIA RTX GPU 做低显存量化卸载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 针对 8GB/12GB/16GB/24GB NVIDIA RTX GPU 的低显存卸载方案
- 便携式模型与 LoRA 目录，.zip 解压即可运行

## 适用场景

- 在 Windows 10/11 本地启动模型推理 WebUI 与 API 服务
- 低显存 RTX 显卡上以 GGUF/FP8 量化运行模型
- 希望免编译、免配置 Python 环境直接使用的场景

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: **Unsloth Windows** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "lighthousesienna/unsloth-windows-local-ai-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 168 --> 174
    line [173, 169]
```

2026-12-02 173 → 2026-12-03 169（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `18b7d9d22c64` · [字段定义](../../DATASET.md)*
