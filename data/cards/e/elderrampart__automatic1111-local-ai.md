# elderrampart/automatic1111-local-ai

⭐ 328 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/elderrampart/automatic1111-local-ai) · 个人维护 · 中文 README

**Windows x64 便携版 Stable Diffusion 图像生成工作室**

面向 Windows 10/11 x64 用户的预配置自包含发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免去 Python 环境冲突和 C++ wheel 手动编译。提供一键启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，checkpoint、LoRA 与 workflow JSON 集中在单一便携目录。安装方式为门户设置命令或下载 .zip 离线解压；最低 4GB 内存（建议 8GB+），针对 8-24GB 显存的 NVIDIA RTX GPU 提供低显存量化方案。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的免配置运行环境
- GGUF 与 FP8 量化，支持 8-24GB 显存的低显存 offloading
- 一键启动 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型与 LoRA 目录管理

## 适用场景

- 在 Windows 上免编译直接本地运行图像生成
- 8GB 显卡上通过量化方案跑 Stable Diffusion
- 需要本地 API 端点接入其他应用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Automatic1111** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8,
> L18: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "elderrampart/automatic1111-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 327 --> 340
    line [339, 328]
```

2026-12-02 339 → 2026-12-03 328（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `20934720f4c7` · [字段定义](../../DATASET.md)*
