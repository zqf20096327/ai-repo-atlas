# AndriiDiakun/mind_os

⭐ 13 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/AndriiDiakun/mind_os) · [官网](https://revelint.io/en/products/mind-os) · 个人维护

**Rust 从零编写的实验性 64 位 AI 原生操作系统，裸机运行 LLM**

以单个 UEFI 文件形态启动的 x86_64 操作系统：自带 no_std 内核、SMP、Ring 3 进程与能力权限、FAT16/32/exFAT 读写（NTFS 只读）、ATA/AHCI/NVMe 驱动与自研 USB 栈。内嵌自研推理引擎 MindLM，通过自身文件系统读取 GGUF 模型并映射到 Ring 3 进程生成 token。当前无网络、无图形桌面，定位为实验系统而非日常发行版；长期目标是以用户上下文（项目、决策、笔记、agent）为核心对象的操作系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自研 MindLM 推理引擎在裸机生成 GGUF 模型 token，非 llama.cpp 移植
- 一个约 34 MiB 的 U 盘镜像即可在无系统机器上启动
- SMP、Ring 3 进程、能力权限与 ELF64 程序支持
- 恢复控制台提供硬件清点、驱动读写测速与日志导出

## 适用场景

- 给无操作系统的机器做硬件清点与诊断
- 读写 FAT/exFAT 磁盘上的文件而不触碰已装系统
- 无需任何宿主 OS 在裸机上运行本地 GGUF 模型对话
- 作为可读 Rust 代码库学习操作系统原理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: **An experimental 64-bit operating system written from scratch in Rust — own UEFI bootloader, own `no_std` kernel, F
> L12: **MindLM** is the language-model engine I wrote from scratch for this system: `no_std`, not a port of llama.cpp and
> L119: The long-term goal of Mind OS is to build an operating system where the main object is not files
> L123: This is not Windows with a built-in assistant. The idea is that the command "continue work on

## 星数曲线

```mermaid
xychart-beta
    title "AndriiDiakun/mind_os 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 14
    line [5, 6, 13, 13]
```

2026-12-18 5 → 2027-01-02 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d3b99a9c4e17` · [字段定义](../../DATASET.md)*
