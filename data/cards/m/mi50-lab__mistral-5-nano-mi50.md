# mi50-lab/mistral-5-nano-mi50

⭐ 13 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mi50-lab/mistral-5-nano-mi50) · 个人维护

**在双 AMD MI50 上本地运行 Mistral 5 Nano 的引擎补丁与教程**

一个展示如何在两张 AMD MI50 32GB（150W 功耗限制）上运行 Mistral 5 Nano（95B MoE）的仓库：提供 qu arch 引擎的补丁与自定义内核、从裸卡到首次问答的分步指南、聊天服务器，以及基准与测量脚本。量化方案为专家 MXFP4、其余 Q8_0，模型文件 59.9 GB。限制：仅支持两张 MI50 32GB、单请求、192K 上下文接近占满显存，作者声明尚无独立复现。许可证 MIT，内核补丁 GPL-2.0，模型文件另有许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- quartz 引擎补丁与自写内核：双卡通过系统 RAM 交换结果，不刷固件不改内核
- 聊天服务器与基准脚本（GPQA Diamond、HumanEval+、IFBench）可复现
- 分步指南覆盖散热、功耗限制、构建到首答，含回滚说明
- 含四卡测量引擎与详细的 TUNING/MEASUREMENTS 文档

## 适用场景

- 用两张二手 MI50 本地跑 Mistral 5 Nano 推理
- 按指南逐步在 Linux 上构建引擎并启动聊天服务
- 复现或验证其在无 MI50 机器上发布的基准分数

## 场景标签

`教程课程` `模型量化` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L30: The engine is quartz. Its pull request 48 brought Mistral 5 Nano to four MI50s. We adapted it for two, wrote new ke
> L56: ```bash
> L59: MODELS=/path/to/models scripts/start.sh                # checks the build and the cards, then starts the server

## 星数曲线

```mermaid
xychart-beta
    title "mi50-lab/mistral-5-nano-mi50 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 14
    line [4, 7, 12, 13, 13]
```

2026-12-27 4 → 2027-01-02 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f796574c753e` · [字段定义](../../DATASET.md)*
