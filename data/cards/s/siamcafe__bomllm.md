# siamcafe/bomllm

⭐ 49 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/siamcafe/bomllm) · [官网](https://huggingface.co/bomllm/turbo-thai-config) · 个人维护

**个人自托管泰语 AI 基础设施：8 机集群的配置、规则与运维文档**

作者公开的自托管 AI 集群仓库：以 Mac Mini M4 Pro 本地运行 27B MLX 模型（约 18.5 tok/s），配合 Open WebUI、LiteLLM、Ollama 组成 8 机、Tailscale 互联的机群，用于推理、代码、图像、语音与音乐生成，替代云端 LLM 账单。仓库主体是版本更新日志、锁定的生成参数配置（GOD CONFIG）、机群蓝图文档（BLUEPRINT/HOW-TO）与 57 条 IRON 安全运维规则，附 docker-compose 生产版本固定。README 未提供面向第三方的安装或部署入口。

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

- 8 机机群：RAM 1,200+ GB、8 GPU、Tailscale 互联、Cloudflare Tunnel 暴露
- Mac Mini M4 Pro 48GB 运行 27B nvfp4 MLX 模型，实测 17–20 tok/s
- GOD CONFIG 锁定生成参数（keep_alive 24h 策略）与 IRON 57+ 安全运维规则
- docker-compose 固定生产版本：Open WebUI、LiteLLM、Qdrant

## 适用场景

- 参考他人的本地 LLM 机群架构与运维经验
- 自建 Open WebUI + LiteLLM + Ollama 生产栈时对照配置
- 制定自托管集群的安全规则与事件处置流程

## 场景标签

 · 领域:AI 基础设施/自托管运维

## 证据(README 行号)

> L1: # BOM LLM — Self-Hosted Thai AI Infrastructure
> L33: ## Architecture
> L35: Full fleet architecture and policies live in BLUEPRINT.md (GOD BLUEPRINT v8.0 — full fleet survey, priority matrix,

## 星数曲线

```mermaid
xychart-beta
    title "siamcafe/bomllm 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-12-02", "2026-12-05"]
    y-axis "stars" 41 --> 50
    line [43, 42, 43, 48, 49, 49]
```

2026-11-02 43 → 2026-12-05 49（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `1429db21e74b` · [字段定义](../../DATASET.md)*
