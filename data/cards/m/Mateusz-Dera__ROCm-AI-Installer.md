# Mateusz-Dera/ROCm-AI-Installer

⭐ 52 · Shell · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/Mateusz-Dera/ROCm-AI-Installer) · 个人维护

**在 Linux AMD GPU 上安装 AI 应用的 ROCm 脚本集**

为使用 AMD GPU 的 Linux 用户提供的 ROCm AI 应用安装脚本：通过 Podman 容器封装 ROCm 环境，以菜单式 Bash 脚本按 GPU 架构安装 ROCm 包，一键部署文本生成（SillyTavern、llama.cpp、KoboldCPP）、图像/视频生成（ComfyUI 及插件）、音乐生成、语音（TTS/ASR）与 3D 生成等多类应用，每个应用以 run.sh 从宿主侧启动，多卡时可为应用指定 GPU。模型与应用在 24GB 显存 GPU 上测试，低显存 GPU 上部分应用可能不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bash 菜单式安装器，按内核读取的 GPU 架构预装 ROCm 包
- Podman 容器封装，应用从宿主侧经 run.sh 启动
- 覆盖文本/图像/音乐/语音/3D 生成等多类 AI 应用清单
- 多 GPU 场景可按应用指定显卡（HIP_VISIBLE_DEVICES）

## 适用场景

- 在 AMD Radeon 显卡的 Linux 机器上部署本地 AI 应用
- 为不同应用分配不同 GPU（如独显跑图像生成）
- 用容器隔离方式管理多套 AI 应用环境

## 场景标签

`图像生成` `视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L2: Installation scripts for an AI applications using ROCm on Linux.
> L78: 1\. Install Podman.
> L109: 5\. Run installer.

## 星数曲线

```mermaid
xychart-beta
    title "Mateusz-Dera/ROCm-AI-Installer 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-12-07"]
    y-axis "stars" 50 --> 53
    line [52, 51, 52, 52]
```

2026-11-07 52 → 2026-12-07 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `88279de4ed98` · [字段定义](../../DATASET.md)*
