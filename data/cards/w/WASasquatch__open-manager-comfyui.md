# WASasquatch/open-manager-comfyui

⭐ 31 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/WASasquatch/open-manager-comfyui) · 个人维护

**ComfyUI 工作区整体管理器：管理包、模型、下载与资源**

面向 ComfyUI 的替代包管理器，管理范围不止 custom nodes：覆盖 Comfy Registry 与 GitHub 仓库的 pack 安装、安装前审查（依赖变更、二进制/pickle/wheel 检查、硬件匹配）、工作流缺失节点审计、模型下载与库管理、CPU/RAM/VRAM 资源监控，以及 Desktop Mode、主题与界面补丁。设计上不向工作流添加节点、加载时不安装内容，提供托管场景的开关锁定与环境变量读取密钥。通过 pip 或 custom node 方式安装。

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

- 安装前审查 pack 内容：依赖变更、二进制、pickle 与 wheel 检查
- 工作流缺口与 Node Audit：缺失节点、重名、import 失败追踪
- 模型下载管理器：断点续传、校验、多盘选择
- 托管锁定开关与环境变量密钥读取，适配远程 ComfyUI

## 适用场景

- 一站式管理 ComfyUI 的 custom nodes、模型文件与下载
- 部署远程/租用 GPU 的 ComfyUI 工作区
- 安装新 pack 前审查其依赖与二进制内容
- 在 ComfyUI 界面内监控显存与硬件负载

## 场景标签

 · 领域:AI 图像生成工具链/开发工具

## 证据(README 行号)

> L5: **A manager for the whole ComfyUI workspace, not just its nodes.**
> L34: The Comfy Registry and your own GitHub repos. Every version, any branch, tag or commit, and each `custom_nodes` fol
> L99: **Extensions**, ComfyUI's missing-nodes links and its **Install** buttons all run through Open Manager.

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/open-manager-comfyui 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-21"]
    y-axis "stars" 23 --> 32
    line [24, 25, 26, 27, 30, 29, 31, 31]
```

2026-11-22 24 → 2026-12-21 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0ebe4e95ac72` · [字段定义](../../DATASET.md)*
