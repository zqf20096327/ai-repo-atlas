# siamcafe/bomllm

⭐ 49 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/siamcafe/bomllm) · [官网](https://huggingface.co/bomllm/turbo-thai-config) · 个人维护

**自托管泰语 AI 基础设施的机群配置与运维文档集**

记录一套 8 台机器自托管 AI 推理机群的架构与运维资料：以 Mac Mini M4 Pro 等硬件运行 MLX/GGUF 量化模型，组合 Open WebUI、LiteLLM、Ollama、ComfyUI、Qdrant、Valkey 等组件，经 Tailscale 组网与 Cloudflare Tunnel 暴露服务。仓库提供 GOD CONFIG 锁定参数、BLUEPRINT 架构文档、HOW-TO 操作手册、57+ 条 IRON 运维规则，并按版本记录机群审计、事故处置与组件升级。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 台机器、1,200+ GB RAM、8 GPU 的 Tailscale 组网机群文档
- GOD CONFIG v12 锁定生成参数（keep_alive 24h 策略）与 BLUEPRINT/HOW-TO 文档
- 57+ 条 IRON 运维安全规则与事故记录（34 起）
- 提供 BOM AI 分层模型（GGUF 格式，Ollama 标签拉取）

## 适用场景

- 参考如何在 Mac Mini/混合 GPU 机器上搭建本地推理栈
- 搭建 Open WebUI + LiteLLM + Ollama 生产组合时借鉴配置
- 自托管机群的运维规则与事故处置流程参考

## 场景标签

 · 领域:AI 基础设施/自托管部署

## 证据(README 行号)

> L1: # BOM LLM — Self-Hosted Thai AI Infrastructure
> L23: It now does **inference, coding, image generation, voice synthesis, music, and live streaming** — all self-hosted.
> L35: Full fleet architecture and policies live in BLUEPRINT.md (GOD BLUEPRINT v8.0 — full fleet survey, priority matrix,

## 星数曲线

```mermaid
xychart-beta
    title "siamcafe/bomllm 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-15", "2026-12-02", "2026-12-06"]
    y-axis "stars" 41 --> 50
    line [42, 43, 48, 49, 49]
```

2026-11-06 42 → 2026-12-06 49（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `0b1474b83067` · [字段定义](../../DATASET.md)*
