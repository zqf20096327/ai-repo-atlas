# WASasquatch/open-manager-comfyui

⭐ 31 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/WASasquatch/open-manager-comfyui) · 个人维护

**ComfyUI 工作区整体管理器：管理包、模型、文件与资源**

面向 ComfyUI 用户的 PyPI 扩展，管理范围覆盖整个工作区：从 Comfy Registry 与自有 GitHub 仓库安装 pack、读取依赖与二进制内容后再安装、下载工作流所需模型、整理模型库、监视 CPU/RAM/VRAM/GPU，并提供 Desktop Mode、OM Nodes、界面补丁、主题等功能。安装时卸载 comfyui-manager，启动需加 --enable-manager 参数；支持 Windows portable、venv/conda、custom node 三种安装方式，并面向远程/托管环境提供开关隔离与环境变量密钥管理。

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

- 安装前审查 pack 的依赖变更、新节点、二进制/pickle/wheel 内容
- 下载管理器支持断点续传、校验与多磁盘选择
- 资源监视器在控制栏显示 CPU/RAM/VRAM/GPU 负载与温度
- 托管锁定：可分别关闭安装、GitHub、下载与重启

## 适用场景

- 统一管理 ComfyUI 的 custom nodes、模型与输出文件
- 远程/租用 GPU 环境下的 ComfyUI 托管管理
- 排查工作流缺失节点与重复命名问题

## 场景标签

 · 领域:AI 生成工具生态/开发工具

## 证据(README 行号)

> L5: **A manager for the whole ComfyUI workspace, not just its nodes.**
> L6: Packs, models, downloads, memory, outputs and your own files · nothing added to your graph · nothing installed at lo
> L34: The Comfy Registry and your own GitHub repos. Every version, any branch, tag or commit, and each `custom_nodes` fol

## 星数曲线

```mermaid
xychart-beta
    title "WASasquatch/open-manager-comfyui 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-22"]
    y-axis "stars" 23 --> 32
    line [24, 25, 26, 27, 30, 29, 31, 31]
```

2026-11-23 24 → 2026-12-22 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8883433bda11` · [字段定义](../../DATASET.md)*
