# 05yuki/deepseek-v4.1-flash-1017-ktransformers

⭐ 14 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/05yuki/deepseek-v4.1-flash-1017-ktransformers) · [官网](https://github.com/05yuki/yuzuri-deepseek-v4.1-flash-1017) · 个人维护

**单机运行 DeepSeek-V4.1-Flash-1017 的 CPU/GPU 混合推理部署脚本集**

一套在单机上运行 DeepSeek-V4.1-Flash-1017 的部署配方：setup.sh 构建针对两个上游提交的补丁，serve.sh 启动 SGLang 服务，run.sh 一键完成下载与启动；384 个路由专家经 KTransformers kt-kernel 在 CPU 上以 MXFP4 运行，注意力与热点专家在 GPU 上经 SGLang 运行。按 RAM 分三条路径：512 GB 跑 MXFP4 checkpoint、单路 256 GB 加专家缓存、64 GB 跑 GGUF 量化包。服务器提供 OpenAI 兼容 API。README 声明当前工作已转入 yuzuri-deepseek-v4.1-flash-1017 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU/GPU 混合推理：MoE 专家跑 CPU MXFP4，注意力跑 SGLang
- setup.sh / serve.sh / run.sh 一键脚本，另提供预构建压缩包跳过构建
- tools/qualify.sh 生成机器端到端验证报告
- 三条硬件路径：512 GB、单路 256 GB、64 GB+GGUF 包

## 适用场景

- 在带 512 GB 内存的工作站上本地运行 DeepSeek-V4.1-Flash-1017
- 内存有限时用 GGUF 量化包在 64 GB 内存机器上运行
- 用 qualify.sh 验证一台机器能否跑通该模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L18: How it runs: the 384 routed experts a layer run on the CPU in MXFP4 through
> L24: This repository is everything needed: patches against two public upstream commits, a setup
> L69: The server speaks SGLang's OpenAI-compatible API on `127.0.0.1:8080`.

## 星数曲线

```mermaid
xychart-beta
    title "05yuki/deepseek-v4.1-flash-1017-ktransformers 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-02", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-31"]
    y-axis "stars" 6 --> 15
    line [7, 9, 8, 10, 11, 12, 14, 14]
```

2026-11-20 7 → 2026-12-31 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c80a35bd0d0c` · [字段定义](../../DATASET.md)*
