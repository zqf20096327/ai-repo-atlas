# sprucevise47/sageattention-2-windows-local-ai

⭐ 164 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/sprucevise47/sageattention-2-windows-local-ai) · 个人维护

**Windows x64 免编译的 SageAttention 2 便携运行包，含本地 WebUI**

面向 Windows 10/11 x64 用户的预配置免安装分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声称免去全局 Python 环境冲突和手动编译 C++ wheel。提供一键启动的浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，内置模型/LoRA 便携目录。安装方式为下载 .zip 解压或使用安装命令；声明最低 4 GB 内存、8 GB 以上推荐。仅支持 NVIDIA RTX GPU（8-24 GB 显存分档说明）。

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

- 预捆绑 CUDA 12.8 与 Triton 的 Windows x64 免编译环境
- GGUF 与 FP8 低显存量化，针对 8/12/16/24 GB NVIDIA RTX GPU 的显存卸载
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型/LoRA/工作流目录结构

## 适用场景

- 在 Windows 上不配置 Python 环境直接运行 SageAttention 2
- 低显存 RTX 显卡上使用 GGUF/FP8 量化推理
- 通过本地 OpenAI 兼容 API 接入其他工具

## 场景标签

`图像生成` `模型量化` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L13: **SageAttention 2 Windows** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with 
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "sprucevise47/sageattention-2-windows-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 163 --> 177
    line [176, 164]
```

2026-12-02 176 → 2026-12-03 164（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `552084881e83` · [字段定义](../../DATASET.md)*
