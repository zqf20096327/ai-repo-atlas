# ALH477/Oligarchy

⭐ 54 · Nix · BSD-3-Clause · 推送 2026-12-28 · [GitHub](https://github.com/ALH477/Oligarchy) · 个人维护

**作者自用的可复现 NixOS 计算平台，集成实时音频、开发、游戏与本地 AI**

由作者 ALH477 开发并作为日常操作系统的可复现 NixOS 配置，从个人学习 Nix 的实验演化为集成环境，覆盖实时音频（QEMU/KVM DSP 虚拟机 + NetJack2）、开发沙箱、游戏、虚拟化（DSP/Coding/Kali/OpenWRT 四个 VM）、本地 AI（Ollama 配 ROCm/CUDA/CPU，含 ai-stack CLI）与实验性分发计算（DCF）。基于 pinned flakes 构建，提供五套按硬件划分的 nixos-rebuild 配置；README 为讽刺风格，实用说明在 docs/architecture.md。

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

- 单 flake 提供五套按硅片划分的 nixos-rebuild 配置
- 本地 AI 栈：Ollama + ROCm/CUDA/CPU，附 ai-stack CLI 与预设
- DSP 虚拟机（QEMU/KVM + NetJack2）与本地 TTS/语音克隆（XTTS-v2、Piper）
- 分层沙箱插件运行时（wasm/native+lua/microVM）与 P2P Nix substituter

## 适用场景

- 在 NixOS 上搭建实时音频工作站（低延迟 DSP 虚拟机）
- 一套 flake 管理日常系统、开发沙箱、游戏与虚拟机
- 本地运行 Ollama 模型并与语音助手/工具集成

## 场景标签

`语音合成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L14: Oligarchy NixOS isn’t some boring distro hack.
> L107: |Personas|studio / gaming / dev / battery / minimal — one switch re-arms kernel, DSP, AI tier, audio quantum & pow
> L116: |AI Stack|Ollama + ROCm / CUDA / CPU (whichever silicon you conscript), `ai-stack` CLI, presets|

## 星数曲线

```mermaid
xychart-beta
    title "ALH477/Oligarchy 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-17", "2026-12-20", "2026-12-31", "2027-01-01"]
    y-axis "stars" 50 --> 55
    line [51, 52, 53, 54, 54]
```

2026-12-02 51 → 2027-01-01 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `e23d89c64d73` · [字段定义](../../DATASET.md)*
