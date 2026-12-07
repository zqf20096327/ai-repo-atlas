# matt-k-wong/mlx-flash

⭐ 144 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/matt-k-wong/mlx-flash) · 个人维护

**在 Apple Silicon 上流式加载权重，运行超过内存容量的 MLX 大模型**

面向 MLX 生态的权重流式推理层：将模型权重从 SSD 按需流式读取，使 16 GB 内存可运行 30B 级、32 GB+ 可运行 70B+ 级模型，且不做额外量化。机制上采用 Holistic Model Patching 包装原始模型层、拦截执行并触发预测性 I/O 调度器（MPC 控制器 + token bucket 节流 SSD 读取）；KV 缓存将最近 128 token 保留 FP16，更早上下文卸载为 8-bit 量化磁盘存储。提供 CLI 与 Python API，需 macOS 13+、Python 3.11+、MLX，安装须从 GitHub 进行（PyPI 同名包为无关项目）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 权重从 SSD 流式读取，模型可大于 RAM 且保持原生精度
- MPC 控制器 + token bucket 的预测性 I/O 调度
- 混合 KV 缓存：128 token FP16 + 旧上下文 8-bit 磁盘量化
- 提供吞吐基准脚本 measure_throughput.py 输出 Markdown/JSON 报告

## 适用场景

- 在基础配置的 MacBook 上运行超出内存的大参数模型
- 避免大模型加载时的 OOM 与 swap 抖动
- 在自有硬件上复现冷启动加载时间与吞吐基准

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: > **Flash Weight Streaming for MLX** — run models larger than your RAM on Apple Silicon.
> L21: `mlx-flash` allows you to run models of **any size** (30B, 70B, even 400B+) on base-spec Macs by streaming weights 

## 星数曲线

```mermaid
xychart-beta
    title "matt-k-wong/mlx-flash 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-21", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-07"]
    y-axis "stars" 137 --> 145
    line [138, 142, 143, 144, 143, 144, 144]
```

2026-11-07 138 → 2026-12-07 144（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `793a377a350d` · [字段定义](../../DATASET.md)*
