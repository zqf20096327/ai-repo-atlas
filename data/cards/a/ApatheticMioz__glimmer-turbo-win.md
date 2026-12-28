# ApatheticMioz/glimmer-turbo-win

⭐ 30 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ApatheticMioz/glimmer-turbo-win) · 个人维护

**面向 RTX 3090 的 Windows 11 llama.cpp 发行版：运行 Muse Glimmer 1.5 30B 长上下文推理**

打包固定版本 llama.cpp（e922afc6）并叠加 12 个经审计补丁的 Windows 11 发行版，目标硬件为单张 24 GB RTX 3090（sm_86）。提供 1M/2M 统一 KV 池、DFlash-2 投机解码、W8A8 prefill、ViT-G/14 视觉输入等多组启动预设，附带 CI 构建来源证明、SHA-256 校验清单、CPU 内核证明脚本与基准结果。安装方式为下载 CI 构建的免安装二进制或从源码编译（需 CUDA Toolkit、VS Build Tools）；Linux 脚本为实验性且 GPU 运行未经验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打包固定 llama.cpp + 12 个补丁，带 CI 构建来源证明与 SHA-256 校验清单
- 1M/2M token 统一 KV 池与 DFlash-2 投机解码预设
- 免安装 AVX2 CPU 二进制（无 AVX-512 zmm 指令）
- 附带内核证明脚本、确定性基准门控与评测结果目录

## 适用场景

- 在单张 RTX 3090 上本地运行 Muse Glimmer 1.5 30B 长上下文推理
- 需要 1M/2M token 上下文窗口的本地 llama-server 工作流
- 复现或审计补丁链与内核证明的 llama.cpp 定制构建

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L19: `glimmer-turbo-win` packages pinned `llama.cpp` (`e922afc6`) plus **12 audited patches**, portable AVX2 CPU binarie
> L24: > For maximum RTX 3090 throughput, lowest VRAM/RAM footprint, and native OpenAI/Anthropic serving with zero `llama.

## 星数曲线

```mermaid
xychart-beta
    title "ApatheticMioz/glimmer-turbo-win 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 26 --> 31
    line [27, 29, 30]
```

2026-12-26 27 → 2026-12-28 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1195416b1fbc` · [字段定义](../../DATASET.md)*
