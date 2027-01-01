# ApatheticMioz/glimmer-turbo-win

⭐ 39 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ApatheticMioz/glimmer-turbo-win) · 个人维护

**面向 RTX 3090 的 Muse Glimmer 1.5 30B llama.cpp Windows 发行版**

针对 Windows 11 与 RTX 3090（sm_86）打包的 llama.cpp 发行版：固定上游 llama.cpp 提交并叠加 15 个经审计的补丁，提供便携 AVX2 CPU 二进制与 CI 构建来源证明。提供 1M/2M 统一 KV 池、DFlash-2 投机解码、W8A8 prefill、视觉投影器等预设（1m/2m/512k/batch64/batch128），并附 production_gate 基准门禁、CPU 内核证明脚本与校验和清单。Linux 构建脚本标注为实验性，完整编译与 GPU 实跑尚未验证。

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

- 固定 llama.cpp e922afc6 + 15 个 SHA-256 校验补丁链
- 1M/2M 统一 KV 池与 DFlash-2 投机解码预设
- CI 构建来源证明（SHA256SUMS + attest-build-provenance）
- production_gate 门禁、roofline 与 CPU 内核证明脚本

## 适用场景

- 在单张 24 GB RTX 3090 上本地运行 Muse Glimmer 1.5 30B
- 需要长上下文（1M/2M）推理与多并发流的服务部署
- 复现带补丁链与校验和证据的 llama.cpp 构建

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Windows 11 (`sm_86`) `llama.cpp` distribution for Muse Glimmer 1.5 30B with DFlash-2, ViT-G/14 vision, and 1M/2M u
> L19: `glimmer-turbo-win` packages pinned `llama.cpp` (`e922afc6`) plus **15 audited patches**, portable AVX2 CPU binarie
> L24: > For maximum RTX 3090 throughput, lowest VRAM/RAM footprint (`98 MiB` P1 WDDM shared), and native OpenAI/Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "ApatheticMioz/glimmer-turbo-win 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 26 --> 40
    line [27, 29, 30, 35, 36, 39]
```

2026-12-26 27 → 2027-01-01 39（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ea1a171d055c` · [字段定义](../../DATASET.md)*
