# 26zl/fedora-kde-setup

⭐ 17 · Shell · MIT · 推送 2026-12-28 · [GitHub](https://github.com/26zl/fedora-kde-setup) · 个人维护

**Fedora 45 KDE 硬件自适应的装后配置脚本集**

面向 Fedora 45 KDE Plasma 6 (Wayland) 的装后安装指南与自动化脚本：检测 NVIDIA/AMD/Intel GPU 与台式机/笔记本形态并适配驱动、低延迟游戏调优、KDE 美化、安全加固、休眠与音频修复、Snapper 快照、模拟器与可选的 Windows 11 虚拟机；其中 LLM 部分是可选项——通过 ollama-setup.sh 安装 Ollama、模型与 Chatbox，或用 strata-setup.sh 部署更大的 Coder 模型（需 Turing 及更新 NVIDIA 卡与约 86 GB 磁盘）。仅支持 x86_64 与默认 Btrfs 布局，原子变体不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 GPU 品牌/代际与台式/笔记本形态自动适配配置
- 可选本地 LLM：ollama-setup.sh 一键装 Ollama+模型+Chatbox
- 低延迟游戏调优与 Secure Boot 下 NVIDIA 模块 MOK 注册流程
- 580xx 老卡分支处理与显存挂起容量检查

## 适用场景

- 装完 Fedora 45 KDE 后一键完成驱动、编解码与游戏调优
- 在 NVIDIA 卡上本地跑 LLM 与聊天界面
- 台式机/笔记本双系统环境下配置 GRUB 与快照回滚

## 场景标签

 · 领域:操作系统/桌面环境配置

## 证据(README 行号)

> L12: Post-installation guide, config files, and scripts for Fedora 45 KDE Plasma 6 on Wayland. Focused on low-latency ga
> L31: |`strata-setup.sh`|An NVIDIA card, Turing or newer (tested with 12 GB of VRAM). About 86 GB for the model files on 
> L32: |`ollama-setup.sh`|An NVIDIA card and about 12 GB of disk: Ollama 2.5 GB, the model 8.7 GB, the Chatbox app 0.2 GB.

## 星数曲线

```mermaid
xychart-beta
    title "26zl/fedora-kde-setup 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-04 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `74bfa776d25e` · [字段定义](../../DATASET.md)*
