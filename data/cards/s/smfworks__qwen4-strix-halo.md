# smfworks/qwen4-strix-halo

⭐ 4 · Shell · MIT · 推送 2026-12-05 · [GitHub](https://github.com/smfworks/qwen4-strix-halo) · [官网](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) · 个人维护

**在 AMD Strix Halo 上以 Q8 本地运行 Qwen4-35B 的部署配方**

一份经过实测的部署配方仓库：在 Ryzen AI Max+ 395（gfx1151）上用 Unsloth 预编译的 llama.cpp ROCm 运行 Qwen4-35B-A3B Q8 量化模型，提供安装脚本、systemd 开机服务、262K 上下文、视觉投影、MTP 投机解码与 85°C 温度熔断守卫，并把服务配置为 Hermes Agent 的主模型。包含供编码 agent 执行的 AGENTS.md 运行手册与逐步校验脚本。仅在一台 128GB Arch 机器上验证；不含 API 鉴权；64GB 内存机器需改用量化档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 262K 上下文、双槽共享 KV 池的 llama-server 配置与逐项 flag 说明
- 85°C / 12.4GB 内存阈值的热保护守卫与 systemd 开机服务
- OpenAI 兼容 API、tool calling、视觉与思考模式，附 Prometheus 指标
- AGENTS.md 逐步运行手册与校验脚本（主机检查、SHA-256、冒烟测试）

## 适用场景

- 在 Strix Halo APU 上复现 Qwen4 Q8 本地推理服务
- 把本地模型接入 Hermes Agent 作为主模型并提供托管模型回退
- 让编码 agent 按 AGENTS.md 自动完成部署并回报各步校验结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **A complete, tested recipe for running Qwen4-35B-A3B at Q8 (Unsloth `UD-Q8_K_XL`) on an AMD Ryzen AI Max+ 395 with 
> L16: |Runtime|Unsloth's pre-built llama.cpp ROCm bundle, release `b12966-mix-e49c75f`, asset `linux-x64-rocm-gfx1151` (l
> L36: Needs a Strix Halo machine (Ryzen AI Max+ 395, `gfx1151`) with about 120 GB of RAM, 70 GB of free disk, systemd, an

## 星数曲线

```mermaid
xychart-beta
    title "smfworks/qwen4-strix-halo 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-17 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7a0a36cf8a38` · [字段定义](../../DATASET.md)*
