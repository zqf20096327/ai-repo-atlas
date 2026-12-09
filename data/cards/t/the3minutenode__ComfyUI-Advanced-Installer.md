# the3minutenode/ComfyUI-Advanced-Installer

⭐ 31 · Batchfile · MIT · 推送 2026-11-24 · [GitHub](https://github.com/the3minutenode/ComfyUI-Advanced-Installer) · [官网](https://www.youtube.com/@The3MinuteNode) · 个人维护

**Windows 一键便携版 ComfyUI 安装器：单文件夹管理全部依赖**

面向 Windows 用户的 ComfyUI 便携式安装脚本：双击 bat 文件后由 uv 在单次流程中下载并安装 ComfyUI、14 个默认自定义节点及固定版本依赖（torch 2.13+CUDA 13、SageAttention、FlashAttention、Triton 等），全部保留在一个文件夹内，不改动系统 Python、PATH 与注册表。提供 run.bat 启动与多个启动器示例（sage-attention、离线、VRAM 预留、自定义目录），update.bat 用固定版本清单统一更新并修复依赖冲突，可通过 nodes.txt 自定义节点集，模型经 extra_model_paths.yaml 复用已有目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 uv 的单遍安装与固定版本依赖管理，含依赖冲突修复机制
- 便携式设计：全部内容保留在单文件夹，删除即卸载，不触碰系统环境
- nodes.txt 自定义节点集，update.bat 自动同步已装节点清单
- 多个启动器示例：sage-attention 加速、离线模式、VRAM 预留等

## 适用场景

- 在 Windows 上快速部署可移动拷贝的 ComfyUI 环境
- 自定义节点依赖互相冲突时用固定版本清单统一管理
- 复用已有的模型文件夹，避免重复下载模型

## 场景标签

 · 领域:AI 绘图/开发工具

## 证据(README 行号)

> L3: One-click portable ComfyUI for Windows. Python 3.13, CUDA 13, SageAttention. Everything in one folder.
> L48: Installed and pinned: torch 2.13.0 + CUDA 13.0, torchvision 0.28.0, torchaudio 2.11.0, numpy 2.5.4, SageAttention 2
> L87: **Default set (14):** ComfyUI-Manager, Easy-Use, KJNodes, Crystools-MonitorOnly, GGUF, SeedVR2 VideoUpscaler, FaceA

## 星数曲线

```mermaid
xychart-beta
    title "the3minutenode/ComfyUI-Advanced-Installer 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-19", "2026-11-26", "2026-12-09"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-10 29 → 2026-12-09 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `2a87b8f6d7ba` · [字段定义](../../DATASET.md)*
