# Yunado/dsh-local-qol

⭐ 33 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Yunado/dsh-local-qol) · 个人维护

**DSH 本地 LLM 插件：管理 thinking 预算与多引擎适配**

面向 DeepSeek Harness（DSH）的插件，用于运行本地或远程 OpenAI 兼容 LLM 服务器（Qwen3.8/MiniMax/DeepSeek/GLM 等）。提供单一适配器下的四种 wire 方言（llama.cpp/NInfer/TabbyAPI/oMLX）、逐请求 thinking 预算与 effort 阶梯（off/low/medium/high/max）、压缩后端、自动 effort 映射与手动覆盖、命名服务器配置列表编辑器与设置 tab。通过 dsh plugin 命令安装，需 DSH 0.3.0-alpha.1 以上与特定 Node 版本，按主机版本提供不同插件 tag。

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

- 单一 OpenAI 兼容适配器覆盖 llama.cpp/NInfer/TabbyAPI/oMLX 四种 wire 方言
- effort 阶梯 off/low/medium/high/max，逐档 thinking 预算（默认 2048/4096/8192/16384）
- 自动 effort 映射：基于模型族提示、/v1/models 元数据与 HTTP 400 校验错误解析
- v0.3.x→v0.4.x 迁移脚本：会话预设 id 归一化、时间戳备份、幂等回写

## 适用场景

- 在 DSH 中接入本地 llama-server 等 OpenAI 兼容后端
- 控制逐请求 reasoning 预算，避免输出帽被 thinking 占满
- 在多个本地模型配置间切换并保留旧会话兼容

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: A quality-of-life plugin for DeepSeek Harness (DSH) for running **local or remote OpenAI-compatible LLM servers** (Q
> L12: - **Serving engines**: any OpenAI-compatible `/v1` server, with dedicated wire dialects for llama.cpp `llama-server
> L90: - **One OpenAI-compatible adapter with four wire dialects.** `llamacpp` covers standard llama-server-compatible sta

## 星数曲线

```mermaid
xychart-beta
    title "Yunado/dsh-local-qol 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 30 --> 34
    line [32, 31, 33, 33]
```

2026-12-17 32 → 2027-01-01 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `779b60b921fe` · [字段定义](../../DATASET.md)*
