# seanyourhighness/L0xRE-Runtime

⭐ 51 · Cuda · 推送 2026-12-15 · [GitHub](https://github.com/seanyourhighness/L0xRE-Runtime) · [官网](https://github.com/seanyourhighness/L0xRE-Runtime/releases/latest) · 个人维护

**在 NVIDIA RTX 30/40/50 GPU 上本地运行 Inkling 与 Qwen4 的推理运行时**

提供引导式安装器，在本地 NVIDIA RTX GPU 上部署 Inkling 或 Qwen4 模型，验证模型文件并创建快捷方式启动本地 OpenAI 兼容服务器。每个模型有 512K 与 1M 上下文配置档，支持 DFlash2 投机解码与可选视觉能力。运行于 Windows 与 Linux（含 WSL2 测试记录），要求至少 12 GB VRAM 与 CUDA 13.3 兼容驱动，需预留 5 GB 磁盘空间；12 GB 显卡下部分模型权重映射到主机内存。README 附带 12 GB GPU 上的吞吐量基准数据与结果下载。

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

- 引导式安装器：选择构建、校验模型文件、创建启动快捷方式
- 512K 与 1M 上下文配置档，两种上下文共享同一模型文件
- DFlash2 投机解码与可选视觉支持
- OpenAI 兼容 API（http://127.0.0.1:8080/v1）供客户端接入

## 适用场景

- 在自己的 RTX 显卡上本地运行 Inkling/Qwen4 而不依赖云端
- 给本地客户端应用接入 OpenAI 兼容接口的模型服务
- 在 12 GB 显卡上按配置档选择 512K/1M 上下文与量化档位

## 场景标签

`编码 Agent` `推理引擎` `模型量化` · 领域:编码与开发

## 证据(README 行号)

> L3: Run **Inkling** or **Qwen4** on your own NVIDIA RTX GPU. The guided installer selects a Windows or Linux build, veri
> L21: Use an **RTX 30, 40 or 50 series GPU with at least 12 GB VRAM** and a CUDA 13.3-compatible NVIDIA driver. Run `nvid

## 星数曲线

```mermaid
xychart-beta
    title "seanyourhighness/L0xRE-Runtime 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 47 --> 52
    line [48, 51, 51]
```

2026-12-14 48 → 2026-12-17 51（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a77914f93792` · [字段定义](../../DATASET.md)*
