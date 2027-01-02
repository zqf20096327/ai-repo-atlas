# prestonlogan/Mistral5-NemoChonk-Nano-Single-DGX-Spark

⭐ 15 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/prestonlogan/Mistral5-NemoChonk-Nano-Single-DGX-Spark) · 个人维护

**在单台 DGX Spark 上运行 NemoChonk 95B 的部署配方**

面向 DGX Spark (GB10) 的单机推理部署配方：通过 git clone 仓库后运行 start.sh 自动安装依赖、下载约 63 GB 权重并启动 Hibana 引擎服务器，对外提供 OpenAI 兼容 API，支持 1M 上下文、图像输入、工具调用与投机解码。README 附带 check.py 验证脚本、bench 基准脚本与结果、.env 配置说明及内存看门狗机制。README 声明为非官方社区配方，需约 100 GB 可用内存，依赖 CUDA 13 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- start.sh 一键安装、下载权重并启动服务器，stop.sh 停止
- 提供 OpenAI 兼容 API，支持图像输入、工具调用、1M 上下文与推理等级
- 附 bench/ 目录的速度与质量测试脚本及原始结果
- 内存看门狗在可用内存低于 3 GiB 时停止服务器

## 适用场景

- 在 DGX Spark 上本地运行 NemoChonk-Nano-95B 模型
- 为本地 AI agent 提供兼容 OpenAI 字段的推理 API
- 复现或核对 README 中报告的速度与质量测试结果

## 场景标签

 · 领域:LLM 推理基础设施

## 证据(README 行号)

> L12: an OpenAI-compatible API with the Hibana
> L13: engine.
> L141: |Engine|prestonlogan/hibana @ `09c401a1e9cf05f0a2640de7d7200a1a61b70fc7`, a fork of Hibana|

## 星数曲线

```mermaid
xychart-beta
    title "prestonlogan/Mistral5-NemoChonk-Nano-Single-DGX-Spark 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 16
    line [5, 7, 9, 12, 15, 15]
```

2026-12-23 5 → 2027-01-02 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bdc8112d49ba` · [字段定义](../../DATASET.md)*
