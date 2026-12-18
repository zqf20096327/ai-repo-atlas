# syv-ai/HyperQwen

⭐ 2,896 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/syv-ai/HyperQwen) · 组织维护

**让消费级 24GB GPU 本地高速服务大 Qwen 模型的 vLLM 补丁集**

提供在单张 24GB 消费级 GPU 上以 vLLM 服务大型 Qwen 模型的完整方案：包含 vLLM 补丁系列、转换后的检查点/重量化管线（requant）与基准测试数据。以 Docker Compose 启动，暴露 OpenAI 兼容 API；提供 mtp/dflash/conc 三种模式，分别面向单用户长回复、代码与数学、以及多并发短请求场景，支持最长 32 万 token 上卡、开启 host memory 后可达模型完整上下文。README 中的速度数字来自 RTX 3090，并征集其他显卡的实测报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- vLLM 补丁系列与转换后的模型检查点（requant 管线）
- OpenAI 兼容 API，三种运行模式（mtp/dflash/conc）按负载切换
- 支持 Hermes、Cline、Open WebUI 等客户端，MODE=agent 下提供 98,304 token 上下文
- 单卡最长 320k token，配合 11 GiB host memory 可达模型完整 1M 上下文

## 适用场景

- 在自己的 RTX 3090/4090 上本地部署 Qwen 大模型
- 为编码 Agent 或聊天应用提供本地 OpenAI 兼容后端
- 在单卡上跑长上下文（数十万 token）推理任务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L24: requests at once get about 2,860 tok/s between them. Underneath it is vLLM with a patch series and a converted
> L35: MODE=mtp docker compose up -d      # one user. Without MODE=mtp: many short requests at once
> L40: that any OpenAI client can use it: base URL `http://127.0.0.1:8000/v1`, model `qwen4`.

## 星数曲线

```mermaid
xychart-beta
    title "syv-ai/HyperQwen 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2739 --> 2909
    line [2753, 2762, 2771, 2778, 2785, 2790, 2793, 2799, 2808, 2814, 2820, 2823, 2831, 2841, 2848, 2853, 2851, 2870, 2875, 2880, 2882, 2885, 2889, 2891, 2895]
```

2026-11-19 2,753 → 2026-12-18 2,895（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9aa1ffc752d1` · [字段定义](../../DATASET.md)*
