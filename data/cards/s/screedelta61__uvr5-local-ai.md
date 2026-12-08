# screedelta61/uvr5-local-ai

⭐ 3 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/screedelta61/uvr5-local-ai) · 个人维护 · 中文 README

**面向 Windows 用户的 UVR5 免安装便携打包分发**

该仓库提供 UVR5（标注为 v3.2.3）的 Windows 10/11 x64 预配置便携分发：内置 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译 C++ wheel 即可启动。提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点的一键启动，附带便携模型/LoRA 目录组织与低显存量化卸载配置。安装方式为门户页给出的安装命令或下载 .zip 离线包解压。README 未具体说明 UVR5 的任务功能，仅描述打包与运行环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携模型与 LoRA 目录，针对 8-24GB NVIDIA RTX GPU 的低显存量化卸载
- 支持 .zip 离线包解压的免安装使用方式

## 适用场景

- 在 Windows 上无需配置 Python 环境直接运行 UVR5
- 在显存 8GB 的 NVIDIA RTX 显卡上以量化方式运行
- 需要本地 WebUI 和 OpenAI 兼容 API 端点的场景

## 场景标签

 · 领域:桌面工具/本地 AI 打包分发

## 证据(README 行号)

> L13: **UVR5** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, 
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L31: |**Memory**|4 GB RAM minimum (8 GB+ recommended)|

## 星数曲线

```mermaid
xychart-beta
    title "screedelta61/uvr5-local-ai 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 250
    line [228, 218, 92, 11, 3, 3]
```

2026-12-02 228 → 2026-12-08 3（-225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `ea86bf247810` · [字段定义](../../DATASET.md)*
