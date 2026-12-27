# ApatheticMioz/glimmer-turbo-win

⭐ 29 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ApatheticMioz/glimmer-turbo-win) · 个人维护

**RTX 3090 单卡运行 Muse Glimmer 1.5 30B 的 llama.cpp 预构建发行**

针对 Windows 11（sm_86）打包固定版本 llama.cpp（e922afc6）加 10 个补丁的发行，附便携 AVX2 CPU 二进制与启动预设，用于在单张 24 GB RTX 3090 上以 llama-server 运行 Muse Glimmer 1.5 30B INT4 模型，支持 1M/2M 统一 KV 池、DFlash-2 投机解码、ViT-G/14 视觉与可选 LoRA。提供预构建 zip、源码构建与实验性 Linux 脚本三条路径，含基准测试、内核证明脚本与 SHA-256 校验清单。限制：Linux GPU 执行未经验证，服务默认绑定 127.0.0.1 且无鉴权。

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

- 打包固定 llama.cpp 与 10 个 SHA-256 校验补丁，提供便携预构建二进制
- 六种启动预设覆盖 1M/2M KV 池、LoRA 与 batch64/128 并发配置
- 附带 production_gate.py 基准门、roofline 脚本与 CPU-only 内核证明
- 可选 OpenAI/Anthropic 兼容代理与聊天模板

## 适用场景

- 在单张 RTX 3090 上本地部署 Muse Glimmer 1.5 30B 量化模型
- 需要 1M/2M 长上下文推理的本地服务场景
- 复现或核验补丁后的 CUDA 内核与基准结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Windows 11 (`sm_86`) `llama.cpp` distribution for Muse Glimmer 1.5 30B with DFlash-2, ViT-G/14 vision, and 1M/2M u
> L19: `glimmer-turbo-win` packages pinned `llama.cpp` (`e922afc6`) plus **10 audited patches**, portable AVX2 CPU binarie
> L115: scripts/start.sh              # default 1m mode on http://127.0.0.1:18020/v1

## 星数曲线

```mermaid
xychart-beta
    title "ApatheticMioz/glimmer-turbo-win 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 26 --> 30
    line [27, 29]
```

2026-12-26 27 → 2026-12-27 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4afc01a682ea` · [字段定义](../../DATASET.md)*
