# qGilbert32/swarmui-stable-diffusion-webui-x64

⭐ 180 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/qGilbert32/swarmui-stable-diffusion-webui-x64) · 个人维护

**Windows x64 便携版 Stable Diffusion 工作室，解压即运行本地生图**

一个预配置、自包含的 Windows 10/11 x64 分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声称无需全局 Python 环境或手动编译 C++ wheel 即可直接启动。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与工作流 JSON 收纳于单一便携目录。面向 8–24GB 显存的 NVIDIA RTX GPU 用户，通过发布页下载安装命令或离线 .zip 压缩包获取。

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

- 预捆绑 CUDA 12.8 与 Triton 的即开即用 Windows x64 环境
- GGUF 与 FP8 低显存量化，支持 8/12/16/24GB RTX 显存档位
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 模型、LoRA、工作流 JSON 集中于便携目录

## 适用场景

- 在 Windows 本地通过浏览器界面生成 Stable Diffusion 图像
- 低显存 RTX 显卡上以 GGUF/FP8 量化运行生成模型
- 通过 OpenAI 兼容 API 在本地调用图像生成服务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **SwarmUI Stable Diffusion** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L35: |**Memory**|4 GB RAM minimum (8 GB+ recommended)|

## 星数曲线

```mermaid
xychart-beta
    title "qGilbert32/swarmui-stable-diffusion-webui-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 179 --> 186
    line [185, 180]
```

2026-12-02 185 → 2026-12-03 180（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `2676468a53a0` · [字段定义](../../DATASET.md)*
