# neural-dreamer/ND-ComfyUI-Launcher

⭐ 21 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/neural-dreamer/ND-ComfyUI-Launcher) · 个人维护 · 中文 README

**Windows 上便携版 ComfyUI 的一窗口启动管理器**

面向 Windows 用户管理任意便携版 ComfyUI 构建：通过预设启动（含 VRAM/注意力/fp8 等参数控件）、一键更新 ComfyUI 与自定义节点、粘贴仓库链接安装节点、粘贴 Hugging Face/Civitai 链接下载模型（支持断点续传与最多 16 并行连接）、workflow 管理与迁移、备份与 GPU 监控。以源码分发，需在本机用脚本构建 EXE。提供 REST API 与 MCP 工具目录（紧凑目录最多 20 个工具，完整目录最多 69 个）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 启动预设覆盖 Standard/Save VRAM/CPU only 等，VRAM、注意力、fp8/fp16 以控件形式设置
- 模型下载支持暂停/续传、16 并行连接与 Hugging Face SHA-256 校验
- 可从另一 ComfyUI 构建迁移模型、节点、workflow（支持硬链接/链接免复制）
- REST API 与 MCP 目录（最多 69 个工具），可在外部客户端中管理 workflow 与下载

## 适用场景

- 不想记命令行参数，一键按预设启动便携版 ComfyUI
- 粘贴链接下载 Hugging Face/Civitai 模型并断点续传
- 把旧 ComfyUI 构建的模型、节点、workflow 迁移到新构建
- 通过 MCP 客户端远程查看 workflow 与发起 Civitai 下载

## 场景标签

 · 领域:AI 图像生成工具链/桌面工具

## 证据(README 行号)

> L5: **A one-window launcher for any portable ComfyUI build on Windows**
> L15: Once installed, you can start ComfyUI without editing launch scripts or remembering command-line options. ND Launch
> L56: ### REST API · MCP 1.18.0

## 星数曲线

```mermaid
xychart-beta
    title "neural-dreamer/ND-ComfyUI-Launcher 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-12-03 19 → 2027-01-02 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `515d3f0c5783` · [字段定义](../../DATASET.md)*
