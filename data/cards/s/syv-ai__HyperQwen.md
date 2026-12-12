# syv-ai/HyperQwen

⭐ 2,875 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/syv-ai/HyperQwen) · 组织维护

**在消费级 GPU 上部署 Qwen 大模型的 vLLM 方案**

针对 24 GB 消费级显卡（RTX 3090 等）的 Qwen 模型部署方案：在 vLLM 之上提供补丁系列与转换后的 checkpoint，通过 Docker Compose 启动，对外暴露 OpenAI 兼容 API；提供 mtp/dflash/conc 三种模式分别面向单用户与高并发场景，附基准测试数字、其他显卡的实测报告与设置指南。面向拥有消费级 GPU 并想在本地运行 Qwen 大模型的用户。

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

- 提供 vLLM 补丁系列与转换后的 checkpoint
- OpenAI 兼容 API（base URL 127.0.0.1:8000/v1）
- 三种 MODE：mtp/dflash 面向单用户，conc（默认）面向多短请求并发
- 收录 RTX 3090 Ti/4090/5090 等其他显卡的实测报告

## 适用场景

- 在自己的 24 GB 显卡上本地部署 Qwen 大模型
- 为编码 agent 提供本地长上下文 API 后端
- 以 Docker 方式提供多请求并发的推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **Qwen4-35B-A3B on one 24 GB consumer GPU, behind an OpenAI-compatible API.** On an RTX 3090 one user gets
> L24: requests at once get about 2,860 tok/s between them. Underneath it is vLLM with a patch series and a converted
> L35: MODE=mtp docker compose up -d      # one user. Without MODE=mtp: many short requests at once

## 星数曲线

```mermaid
xychart-beta
    title "syv-ai/HyperQwen 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2679 --> 2892
    line [2696, 2709, 2721, 2731, 2742, 2753, 2762, 2771, 2778, 2785, 2790, 2793, 2799, 2808, 2814, 2820, 2823, 2831, 2841, 2848, 2853, 2851, 2870, 2875]
```

2026-11-13 2,696 → 2026-12-12 2,875（+179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8caf0ac57245` · [字段定义](../../DATASET.md)*
