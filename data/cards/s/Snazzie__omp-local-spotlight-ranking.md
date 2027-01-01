# Snazzie/omp-local-spotlight-ranking

⭐ 3 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Snazzie/omp-local-spotlight-ranking) · 个人维护

**在本地 GPU 上为 omp 排序工具输出的隐私插件**

为 omp 编码代理提供本地排序的插件：通常工具输出会被送往 Stencil 云端 Spotlight 服务挑选相关行，本插件改为在本机 GPU 上运行小模型（默认 Qwen3 1.7B，可选 Granite 4.0 1B、Qwen3.5 0.8B），通过读取模型注意力头对输出行打分，仅保留相关行且内容不出本机。要求约 4 GB 显存的 NVIDIA GPU 或 Apple Silicon，需 uv 与 Stencil 凭据；也支持局域网内另一台机器运行服务，或改用云端模型（不具隐私性）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地注意力头打分替代云端 Spotlight，内容仅发往 127.0.0.1
- 提供 Qwen3 1.7B、Granite 4.0 1B、Qwen3.5 0.8B 三个本地模型选项
- 支持局域网内其他机器代为排序，可回退到本机
- 附带 calibrate.py、eval_chat.py 等基准复现脚本

## 适用场景

- 希望工具输出排序不出本机的 omp 用户
- GPU 显存有限时选更小的本地排序模型
- 在局域网内用算力更强的机器代为排序

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5: omp can trim long tool output (files, logs, search results) down to the lines that matter before your model reads it
> L20: - **Ranking stays on your machine.** Tool output, your task and the command are sent only to `127.0.0.1`, and from 
> L129: The server reads the output with the first 21 of 28 layers of Qwen3 1.7B (33 of 40 for Granite 4.0 1B, 16 of 24 fo

## 星数曲线

```mermaid
xychart-beta
    title "Snazzie/omp-local-spotlight-ranking 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4b868e3c0321` · [字段定义](../../DATASET.md)*
