# colinschneider298/invokeai-cuda-x64

⭐ 157 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/colinschneider298/invokeai-cuda-x64) · 个人维护

**Windows x64 CUDA 便携版 InvokeAI 本地 AI 图像生成工作室分发**

本项目是 InvokeAI v2.7.8 的预配置 Windows 10/11 x64 便携分发：内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，解压或通过门户安装后直接启动，无需全局 Python 环境与 C++ wheel 编译。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，以单目录管理 checkpoints、LoRA 与工作流 JSON，面向 8GB-24GB 显存的 NVIDIA RTX 用户。模型与权重路径、配置示例均在 config/settings.json 中给出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预捆绑 CUDA 12.8 与 Triton 的免编译便携环境
- GGUF/FP8 低显存量化与内存卸载（8/12/16/24GB RTX）
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- FlashAttention-2/SageAttention 注意力内核集成

## 适用场景

- 在 Windows 上免配置 Python 环境直接运行 InvokeAI 生图
- 低显存 GPU 上用量化运行时生成分数模型输出
- 本地启动 API 端点供其他程序调用

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3: **InvokeAI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**
> L13: **InvokeAI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trit
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "colinschneider298/invokeai-cuda-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 156 --> 167
    line [166, 157]
```

2026-12-02 166 → 2026-12-03 157（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `2583a4b7bb4d` · [字段定义](../../DATASET.md)*
