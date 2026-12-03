# digestonyx9347/flux-1-dev-local-gguf-forge-webui-x64

⭐ 174 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/digestonyx9347/flux-1-dev-local-gguf-forge-webui-x64) · 个人维护

**Windows x64 便携整合包：本地运行 Flux.1 Dev 图像生成 WebUI**

面向 Windows 10/11 x64 的预配置便携发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译即可启动。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，针对 8–24GB NVIDIA RTX 显卡做显存卸载，模型、LoRA 与 workflow JSON 集中在单一便携目录。安装方式为下载页 setup 命令或离线 .zip 解压。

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

- 捆绑 CUDA 12.8 / Triton / FlashAttention-2 / SageAttention 运行时
- GGUF 与 FP8 量化支持 8/12/16/24GB 显存的显存卸载
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 模型与 LoRA 目录便携化组织

## 适用场景

- 在本地 NVIDIA 显卡上运行 Flux.1 Dev 生成图像
- 不污染全局 Python 环境的便携式部署
- 通过 API 端点对接其他工具调用图像生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Flux.1 Dev Local Studio GGUF Forge Suite** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribut
> L18: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "digestonyx9347/flux-1-dev-local-gguf-forge-webui-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 173 --> 183
    line [182, 174]
```

2026-12-02 182 → 2026-12-03 174（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 low · 依据 README sha `5ea746b27679` · [字段定义](../../DATASET.md)*
