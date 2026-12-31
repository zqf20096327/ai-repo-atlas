# KyokoTanaami/strata-relic

⭐ 97 · MIT · 推送 2026-12-30 · [GitHub](https://github.com/KyokoTanaami/strata-relic) · 个人维护

**在 12 GB RTX 3060 上高吞吐运行 Qwen4-35B-A3B 的 Strata CUDA 补丁**

对 Strata 推理引擎的 37 文件 CUDA 补丁，目标是在 12 GB RTX 3060 上跨 GPU VRAM、系统 RAM 与 SATA SSD 分层放置 MoE 专家运行 Qwen4-35B-A3B。机制包括 SSD/RAM/VRAM 三层数据搬运、DFlash2 投机解码草稿器、后缀复制接受路径与 AVX2/CUDA 算术内核改造。Windows 提供 ZIP 便携包（捆绑 Python、cuBLAS、WebUI 与 API 服务器），Linux 需按补丁从源码编译。仅 Qwen4-35B-A3B 有基准数据，其他量化与模型为尽力而为。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 VRAM/RAM/SATA SSD 三层放置专家的推理运行补丁
- DFlash2 投机草稿器与后缀复制接受路径
- Windows ZIP 捆绑 WebUI、OpenAI 兼容 API 与 Anthropic Messages API 服务器
- 零 fast-math 编译并附基准记录与 SHA-256 校验

## 适用场景

- 在 12 GB 消费级显卡上本地运行大 MoE 模型
- 为 Open WebUI / SillyTavern / Cline 等客户端提供本地 API 后端
- 在 SATA SSD 环境下降低 RAM 占用运行推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A custom CUDA fork of Strata built to run Qwen4-35B-A3B at high throughput across GPU VRAM, system RAM, and a regula
> L11: 1. Extract `strata-relic-v0.2.0-windows-x64-cuda13.zip` from GitHub Releases v0.2.0 to a writable folder. Requires 
> L27: The patch compiles and runs on Linux as well using the 1-line GCC template fix contributed by muazkadan. See patche

## 星数曲线

```mermaid
xychart-beta
    title "KyokoTanaami/strata-relic 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 89 --> 98
    line [90, 97]
```

2026-12-30 90 → 2026-12-31 97（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d1562d11e2d2` · [字段定义](../../DATASET.md)*
