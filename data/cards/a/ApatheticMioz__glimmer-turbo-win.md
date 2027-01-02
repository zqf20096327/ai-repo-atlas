# ApatheticMioz/glimmer-turbo-win

⭐ 39 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ApatheticMioz/glimmer-turbo-win) · 个人维护

**面向 RTX 3090 的 Windows llama.cpp 发行版：跑 Muse Glimmer 1.5 30B**

将固定版本 llama.cpp（e922afc6）与 17 个 SHA-256 校验的补丁打包为 Windows 11 发行版，针对单张 24 GB RTX 3090（sm_86），提供 DFlash-2 投机解码、ViT-G/14 视觉、1M/2M 统一 KV 池的多种启动预设（1m/2m/512k/batch64/batch128）。发布包为 CI 构建的可移植 AVX2 二进制，带构建来源证明与校验文件；也提供源码编译脚本与实验性 Linux 脚本。README 注明 Glimmer Forge 为其主要引擎，本发行版面向偏好 llama-server 工作流的用户。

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

- 17 个 SHA-256 校验补丁的固定版本 llama.cpp 打包
- 1M/2M 统一 KV 池等 6 种启动预设，环境变量可覆盖默认值
- CI 构建、可移植 AVX2 二进制，附 SHA256SUMS 与构建来源证明
- 源码构建脚本与实验性 Linux 脚本（补丁链一致，CUDA 哈希校验）

## 适用场景

- 在单张 RTX 3090 上本地运行 Muse Glimmer 1.5 30B
- 需要超长上下文（最高 2M token KV 池）的本地推理部署
- 通过 llama-server 的 OpenAI/Anthropic 兼容接口给本地编码 agent 提供后端
- 复现带补丁链与校验证明的 llama.cpp 构建

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Windows 11 (`sm_86`) `llama.cpp` distribution for Muse Glimmer 1.5 30B with DFlash-2, ViT-G/14 vision, and 1M/2M u
> L20: `glimmer-turbo-win` packages pinned `llama.cpp` (`e922afc6`) plus **17 SHA-256-verified patches**, portable AVX2 CP
> L25: > Glimmer Forge is the primary RTX 3090 engine: higher throughput, `100 MiB` flat P1 WDDM shared memory, and native

## 星数曲线

```mermaid
xychart-beta
    title "ApatheticMioz/glimmer-turbo-win 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 26 --> 40
    line [27, 29, 30, 35, 36, 39, 39]
```

2026-12-26 27 → 2027-01-02 39（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a753ff7f9605` · [字段定义](../../DATASET.md)*
