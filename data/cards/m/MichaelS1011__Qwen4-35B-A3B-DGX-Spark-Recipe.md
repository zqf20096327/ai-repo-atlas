# MichaelS1011/Qwen4-35B-A3B-DGX-Spark-Recipe

⭐ 10 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/MichaelS1011/Qwen4-35B-A3B-DGX-Spark-Recipe) · 个人维护

**在 DGX Spark 上本地运行 Qwen4-35B-A3B 的实测调优配方**

以教程/配方形式记录在单台 NVIDIA DGX Spark（GB10，LPDDR5X 无 HBM）上用 llama.cpp 运行 Q8 量化 Qwen4-35B-A3B 的完整方案：给出 llama-server 命令行与逐参数说明、MTP 与 DFlash2 两种投机解码 drafter 的实测对比、prefill 瓶颈分析、prefix cache 与 KV cache 表现，以及 agent 客户端集成注意事项。文中声明所有数字来自单机单构建实测，估计值有标注；另提供德语版 README。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供完整 llama-server 命令行、systemd 服务文件与逐 flag 说明
- MTP 与 DFlash2 两种 drafter 的实测吞吐对比与按工作负载选型表
- 393k 统一 KV 池与 prefix cache 行为的实测发现（系统提示追加一句可致 48 秒重算）
- 分析 prefill 受限于 llama.cpp MoE 逐 expert 矩阵乘路径

## 适用场景

- 我在 DGX Spark 上部署本地大模型推理服务时照抄配置
- 为代码/agent 工作负载选择投机解码 drafter 和参数
- 调优长上下文与多槽位并行下的 KV cache 设置

## 场景标签

`教程课程` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L1: # Qwen4-35B-A3B in Q8 on a DGX Spark (GB10) — a measured recipe
> L3: Everything below was measured on one machine, with one build, using the flags in
> L61: |llama.cpp|`1.1.1-dev`, commit `1579b02`|

## 星数曲线

```mermaid
xychart-beta
    title "MichaelS1011/Qwen4-35B-A3B-DGX-Spark-Recipe 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 5 --> 12
    line [6, 7, 8, 9, 11, 10, 10]
```

2026-12-06 6 → 2026-12-26 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d589c3c31706` · [字段定义](../../DATASET.md)*
