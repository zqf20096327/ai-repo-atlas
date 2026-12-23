# Yunado/dsh-local-qol

⭐ 31 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Yunado/dsh-local-qol) · 个人维护

**DeepSeek Harness 插件：管理本地 Qwen3.8 等模型的 thinking 预算与压缩**

面向 DeepSeek Harness（DSH）宿主的质量插件：为本地或远程 OpenAI 兼容 LLM 服务器提供统一适配器，按 llama-server、NInfer、TabbyAPI、oMLX 四种线路方言逐请求发送 thinking 预算与 effort 字段；提供 off/low/medium/high/max 档位阶梯与分档预算（默认 2048/4096/8192/16384）、压缩后端使 thinking 不占输出帽、auto-review 的输出上限与 effort 控制、模型族自动映射加手动覆盖，以及设置页的具名服务器配置编辑。通过 dsh plugin 命令安装，需 DSH 0.3.0-alpha.1 及以上与 Node ^24.22.3/>=26.13.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 OpenAI 兼容适配器覆盖四种线路方言，逐方言路由 effort/budget 字段
- off/low/medium/high/max 档位阶梯与分档 thinking 预算（默认 2048/4096/8192/16384）
- auto-review 专用输出上限与 reasoning effort 控制（默认 4096，可关闭）
- 按模型族提示与 /v1/models 元数据自动映射，支持手动逐档覆盖

## 适用场景

- 在 DSH 中用 llama-server 等本地服务器跑 Qwen3.8 并控制 thinking 开销
- 为不同本地/远程模型配置逐档推理预算与映射
- 管理多套本地模型服务器 profile 并做会话迁移

## 场景标签

 · 领域:LLM 基础设施/本地推理

## 证据(README 行号)

> L9: A quality-of-life plugin for DeepSeek Harness (DSH) for running **local or remote OpenAI-compatible LLM servers** (Q
> L12: - **Serving engines**: any OpenAI-compatible `/v1` server, with dedicated wire dialects for llama.cpp `llama-server

## 星数曲线

```mermaid
xychart-beta
    title "Yunado/dsh-local-qol 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-23"]
    y-axis "stars" 30 --> 33
    line [32, 31, 31]
```

2026-12-17 32 → 2026-12-23 31（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7e131102ecb4` · [字段定义](../../DATASET.md)*
