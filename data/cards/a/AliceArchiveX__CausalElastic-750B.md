# AliceArchiveX/CausalElastic-750B

⭐ 42 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AliceArchiveX/CausalElastic-750B) · 个人维护 · 中文 README

**在消费级 Windows PC 上直接运行 748B DeepSeek 官方权重的本地推理引擎**

提供本地推理服务，以只读方式直接挂载 DeepSeek-V4.1-Flash-1214 官方 safetensors 权重（475.26 GiB），目标是在 8 GB 显卡 + 32/64 GB 内存的 Windows 消费级 PC 上运行。机制上分三档：默认动态精度自适应模式（置信度门控稀疏路由 + 内存内 3.50 bpw 在线转码）、严格精确 MoE 模式（--strict-exact）、0-SSD 快速预览模式（默认关闭）。零额外磁盘缓存，附 Web UI 模式切换、OpenAI /v1 兼容 API、基准复现脚本与原始运行日志；README 声明完整学术基准尚未运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读挂载官方 475.26 GiB safetensors，默认 0 字节写盘，在线 3.50 bpw 转码仅发生在内存
- 三种模式经 Web UI 切换：Adaptive / Strict Exact / 0-SSD Preview，服务器按内存与显存自动适配
- 提供基准复现工具 run_bench.py 与未修改的 JSON 运行日志
- 标准 OpenAI /v1 API 与 1M 分层上下文、并行工具调用、thinking-effort 控制

## 适用场景

- 在 8 GB 显存的 Windows 消费级电脑上本地运行 748B 官方权重
- 接入 OpenCode、Cline 等标准 OpenAI /v1 客户端做本地推理
- 对比自适应模式与严格精确模式的精度与速度基线

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run the official `DeepSeek-V4.1-Flash-1214` (748B / `475.26 GiB`) checkpoint directly on Windows consumer PCs from
> L11: - **Full inference features & hardware scaling**: Full 40-layer routing, native thinking-effort control (`20 / 50 /

## 星数曲线

```mermaid
xychart-beta
    title "AliceArchiveX/CausalElastic-750B 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 7 --> 45
    line [10, 42]
```

2026-12-21 10 → 2026-12-22 42（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1f4f94f70d3a` · [字段定义](../../DATASET.md)*
