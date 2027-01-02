# ALH477/Oligarchy

⭐ 54 · Nix · BSD-3-Clause · 推送 2026-12-28 · [GitHub](https://github.com/ALH477/Oligarchy) · 个人维护

**面向个人用户的 NixOS 定制发行版，集成实时音频、游戏与本地 AI**

由作者作为日常操作系统开发的可复现 NixOS 平台，源自个人学习 Nix 的实验。通过 pinned flake 提供六种硬件配置，覆盖实时音频 DSP（QEMU/KVM 虚拟机 + NetJack2）、游戏、虚拟化（DSP/编码/Kali/OpenWRT 四个 VM）、本地 AI（Ollama 配合 ROCm/CUDA/CPU）等，以 studio/gaming/dev/battery/minimal 等 persona 一键切换内核、AI 层与音频配置。README 以讽刺口吻撰写，实际说明指向 docs/architecture.md；提供 ISO 下载与 Calamares 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 pinned flakes 的可复现 NixOS 配置，68k 行代码
- DSP 虚拟机采用 RT BORE 内核，提供低延迟实时音频路径
- 本地 AI 栈：Ollama 支持 ROCm/CUDA/CPU，含 ai-stack CLI 与预设
- 分层沙箱插件运行时（wasm/native+lua/microVM）与 P2P Nix substituter

## 适用场景

- 在 Framework 16 等笔记本上运行集成的日常 Linux 桌面
- 低延迟实时音频制作与 DSP 处理
- 本地运行 Ollama 模型进行语音克隆与代理式 AI 任务
- 游戏与开发一体化环境配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: > This README is written in-character (satire — decrees, fake legal threats, all of it). For the plain, practical v
> L120: |AI Stack|Ollama + ROCm / CUDA / CPU (whichever silicon you conscript), `ai-stack` CLI, presets|

## 星数曲线

```mermaid
xychart-beta
    title "ALH477/Oligarchy 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 50 --> 55
    line [51, 52, 53, 54, 54]
```

2026-12-03 51 → 2027-01-02 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5328979176c9` · [字段定义](../../DATASET.md)*
