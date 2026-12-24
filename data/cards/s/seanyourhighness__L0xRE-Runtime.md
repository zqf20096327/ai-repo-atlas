# seanyourhighness/L0xRE-Runtime

⭐ 53 · Cuda · 推送 2026-12-23 · [GitHub](https://github.com/seanyourhighness/L0xRE-Runtime) · [官网](https://github.com/seanyourhighness/L0xRE-Runtime/releases/latest) · 个人维护

**在 NVIDIA RTX GPU 本地运行 Qwen 等模型的推理运行时**

面向 RTX 30/40/50 系列 GPU 的本地模型运行时，通过引导式安装器部署自包含的 Windows/Linux 构建（捆绑 CUDA 13.3 与编译器运行库），验证模型文件后启动 OpenAI 兼容的本地服务器并内置 WebUI。提供 512K 与 1M 上下文的 13 个 profile，支持 DFlash2 投机解码、按需视觉能力与 12GB/16GB 显存余量管理。基于上游 llama.cpp main 以标记化 hook 方式维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自包含安装包捆绑 CUDA 13.3 与编译器运行库，无需单独安装 Toolkit
- 13 个 profile 覆盖 8GB–24GB+ 显存，含 512K/1M 上下文选项
- OpenAI 兼容 API 与内置 WebUI，支持 DFlash2 投机解码
- 部分 profile 将专家卸载到 CPU 的混合显存方案

## 适用场景

- 在本地 RTX 3060/4090/5090 上运行 Qwen 系列模型并接入自有应用
- 低显存显卡上以量化 profile 运行大上下文模型
- 通过 OpenAI 兼容接口替换云端 API 做本地推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Run **Inkling**, **Qwen4**, **Muse Glimmer 1.5**, and **Qwen3.8 27B** on your own NVIDIA RTX GPU. The guided install
> L65: Leave the launcher running. Once the model loads, open the built-in WebUI at http://127.0.0.1:8080/ (pass `-- --no-

## 星数曲线

```mermaid
xychart-beta
    title "seanyourhighness/L0xRE-Runtime 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 47 --> 54
    line [48, 51, 52, 53, 53]
```

2026-12-14 48 → 2026-12-24 53（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bf1d036d6787` · [字段定义](../../DATASET.md)*
