# siamcafe/bomllm

⭐ 48 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/siamcafe/bomllm) · [官网](https://huggingface.co/bomllm/turbo-thai-config) · 个人维护

**自托管泰语 AI 基础设施的架构与运维文档仓库**

记录一套由 8 台机器组成、经 Tailscale 互联的自托管 AI 舰队：Mac Mini M4 Pro 运行 OpenThai 2.2（Qwen4-35B-A3B，Ollama MLX）提供泰语聊天，i9+RTX 5060 Ti 承担 ComfyUI+FLUX 图像与语音/音乐合成，C2 云机运行 LiteLLM、Open WebUI、Valkey、Qdrant。仓库内容为版本更新日志、GOD CONFIG/BLUEPRINT/HOW-TO 文档索引、57+ 条 IRON 安全规则与事故记录，供自建同类栈的运维者参考。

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

- 8 机舰队架构：LiteLLM + Open WebUI + Ollama MLX 生产栈
- GOD CONFIG v12 锁定生成参数，keep_alive 24h 策略
- 57+ IRON 安全规则与 34 起事故的运维记录
- 通过 Cloudflare Tunnel 暴露公网 HTTPS，API key 门控

## 适用场景

- 参考其 BLUEPRINT/HOW-TO 搭建自己的本地 LLM 舰队
- 了解 Mac Mini 上以 Ollama MLX 运行泰语模型的实测参数
- 借鉴 LiteLLM/Open WebUI 的生产化配置与升级流程

## 场景标签

 · 领域:LLM 基础设施/自托管部署

## 证据(README 行号)

> L1: # BOM LLM — Self-Hosted Thai AI Infrastructure
> L29: Everything meshes over **Tailscale**; public HTTPS via **Cloudflare Tunnel**; every API key-gated.
> L35: Full fleet architecture and policies live in BLUEPRINT.md (GOD BLUEPRINT v8.0 — full fleet survey, priority matrix,

## 星数曲线

```mermaid
xychart-beta
    title "siamcafe/bomllm 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-16", "2027-01-01"]
    y-axis "stars" 47 --> 50
    line [49, 48, 48]
```

2026-12-02 49 → 2027-01-01 48（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `11df76ede5e9` · [字段定义](../../DATASET.md)*
