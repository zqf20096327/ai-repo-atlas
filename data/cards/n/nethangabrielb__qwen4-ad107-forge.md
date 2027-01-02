# nethangabrielb/qwen4-ad107-forge

⭐ 24 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/nethangabrielb/qwen4-ad107-forge) · 个人维护

**在 6 GB VRAM 笔记本上本地运行 Qwen4-35B-A3B 的推理栈**

面向特定硬件（RTX 4050 Laptop / 16 GB RAM / Windows 11）的本地推理调优栈，基于 Basalt-Ada（sm_89 分支）运行 35B MoE 模型，支持 64K 上下文。关键机制包括分页 k8v4 KV 流式读取、Q8_0 NVMe 专家权重流（Engram）、DFlash2 投机解码、RAM 空间回收补丁、WDDM 死锁修复补丁，以及带温度/内存阈值自动中止的 telemetry watchdog。提供 qwen4 等 profile 命令以热切换加载/卸载模型，并在 127.0.0.1:8080 提供 OpenAI/Anthropic 兼容端点。限制：明确要求原生 Windows 11 x64（不可用 WSL2）与 sm_89 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 64K 本地 profile（Baseline/SC117/Swarm/Writing）通过 qwen4* 命令热切换
- OpenAI/Anthropic 兼容本地端点（127.0.0.1:8080/v1）与 POST /v1/trim 内存回收
- 分页 KV 流式（k8v4）+ Q8_0 NVMe Engram + DFlash2 投机解码
- ABBA 实验验证的补丁集与 telemetry_watchdog 自动中止保护

## 适用场景

- 在没有独显大显存的 Windows 笔记本上本地运行 35B MoE 模型
- 为 Continue/Open WebUI/Cline 等客户端提供本地兼容端点
- 需要 64K 长上下文推理与 NIAH/IFEval 复现基准测试

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L3: **Hardware-bespoke local inference stack for `Qwen4-35B-A3B` at up to 65,536 (64K) context on 6 GB VRAM / 16 GB RAM 
> L5: Built on Basalt-Ada (`v0.7.2-ada.6+`, `sm_89`, `qwen4exp`), engineered, patched, and ABBA-verified specifically for 
> L68: All profiles serve on `http://127.0.0.1:8080/v1` (OpenAI- and Anthropic-compatible) and can be controlled globally 

## 星数曲线

```mermaid
xychart-beta
    title "nethangabrielb/qwen4-ad107-forge 星数(近 12 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 25
    line [6, 12, 14, 16, 17, 18, 19, 20, 21, 23, 24, 24]
```

2026-12-14 6 → 2027-01-02 24（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2306cfb635e7` · [字段定义](../../DATASET.md)*
