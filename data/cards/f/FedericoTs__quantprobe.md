# FedericoTs/quantprobe

⭐ 93 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/FedericoTs/quantprobe) · [官网](https://federicots.github.io/quantprobe/) · 个人维护

**下载前预测 GGUF 模型在你机器上的速度与内存放置**

面向本地运行 LLM 的命令行工具：读取本机硬件（VRAM/RAM/磁盘带宽），在下载前预测任意 GGUF 模型的 tok/s 与显存/内存/磁盘分层放置方案，并给出可直接执行的 llama.cpp 命令（quantprobe auto 可自动完成下载与启动）。提供自校准机制（quantprobe calibrate 用本机基准锚定预测）、层感知量化构建、质量验证（困惑度与 KL 散度）以及可发布的预注册预测偏差记录。通过 pip 安装，运行在原版 llama.cpp 之上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载前一秒预测模型速度并标注绑定资源（disk-bound/bandwidth-bound）
- quantprobe calibrate 用本机实测基准锚定预测（声称误差中位数 5.8%）
- 层感知量化：探测各层脆弱带后保护脆弱层、压缩其余部分
- quantprobe audit-ollama 读取并评估 Ollama 实际选择的放置方案

## 适用场景

- 下载大模型前先判断自己 16GB 内存/6GB 显存的机器能不能跑、能跑多快
- 为特定硬件生成量化的分层放置方案与 llama.cpp 启动命令
- 比较不同量化配置在同尺寸文件下的质量损失
- 核查他人在特定硬件上发布的推理速度数据是否可信

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L13: Most tools help you pick a quantization someone else built. This one **measures your model, then builds a file that
> L75: - **Predicts tok/s before you download** — across every placement (all-VRAM, hybrid, expert-split, CPU, disk-stream
> L83: - Runs on stock llama.cpp. No custom runtime, nothing to build.

## 星数曲线

```mermaid
xychart-beta
    title "FedericoTs/quantprobe 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 89 --> 94
    line [91, 92, 90, 93, 93]
```

2026-10-27 91 → 2026-11-29 93（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f7f537c8539e` · [字段定义](../../DATASET.md)*
