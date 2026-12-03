# arete303/topaz-gigapixel-ai-8-local

⭐ 176 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/arete303/topaz-gigapixel-ai-8-local) · 个人维护

**面向 Windows x64 用户的 Topaz Gigapixel AI 8 便携分发包与下载入口**

自称 Topaz Gigapixel AI 8 的预配置 Windows 10/11 (x64) 便携发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声称无需全局 Python 环境即可直接启动。提供一键本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型/LoRA/工作流 JSON 集中于便携目录。最低内存 4GB（建议 8GB+），需 NVIDIA RTX GPU（8-24GB 显存有对应量化配置）。通过 Release Portal 下载 zip 解压运行。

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

- 捆绑 CUDA 12.8 与 Triton 的开箱即用 Windows x64 环境
- GGUF 与 FP8 低显存量化，适配 8/12/16/24GB NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型、LoRA 与工作流目录管理

## 适用场景

- 在 Windows 本地运行 Topaz Gigapixel AI 8 无需自行配置环境
- 通过浏览器界面在 127.0.0.1:7860 使用本地工作室
- 在低显存 NVIDIA GPU 上以量化模式运行

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: **Topaz Gigapixel AI 8** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUD
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "arete303/topaz-gigapixel-ai-8-local 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 175 --> 184
    line [183, 176]
```

2026-12-02 183 → 2026-12-03 176（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `618985422cdc` · [字段定义](../../DATASET.md)*
