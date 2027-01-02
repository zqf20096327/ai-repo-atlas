# VideoBeeYT/BeeFast

⭐ 4 · Cuda · MIT · 推送 2026-12-31 · [GitHub](https://github.com/VideoBeeYT/BeeFast) · [官网](https://github.com/VideoBeeYT/UnderVolta) · 个人维护

**面向 Tesla V100 的 Qwen4-35B-A3B 推理引擎**

BeeFast 是基于 VoltaXceed 的实验性分支，为 sm_70 架构的 Tesla V100/V100S 提供 Qwen4-35B-A3B 的推理服务：以源码构建生成 Qwen4 专用二进制，通过 beefast CLI 完成 fetch/doctor/serve/bench/keeper 流程，暴露 OpenAI 兼容 HTTP API（默认 127.0.0.1:8094/v1），支持 DFlash2-B16 投机解码与最多 256K 上下文。要求 Linux x86_64、CUDA 12.9、2x V100-16GB，README 附带 AI-agent 安装手册（AGENTS.md）。仅支持这一个模型，更多模型尚未提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 OpenAI 兼容 API 服务与基准测试 CLI（beefast serve/bench/fetch/doctor）
- 支持 DFlash2-B16 投机解码与 --ctx 256..1048576 上下文配置
- 自带 AI-agent 安装手册 AGENTS.md，可交给 Codex/Claude Code/OpenCode 执行安装
- 支持 4 slot 并发批处理服务（--slots/--max-active/--rows）

## 适用场景

- 在 2x V100-16GB 服务器上本地部署 Qwen4-35B-A3B 推理 API
- 复现 README 中的 prefill/decode/并发基准测试数据
- 让 AI agent 按手册自动完成安装、验证与故障排查

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: BeeFast - Qwen4-35B-A3B inference for Tesla V100 / V100S (sm_70)
> L117: 3. Serve the local OpenAI-compatible API (default `http://127.0.0.1:8094/v1`)
> L157: BeeFast keeps the VoltaXceed codebase and CLI and adds V100-specific

## 星数曲线

```mermaid
xychart-beta
    title "VideoBeeYT/BeeFast 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5f886e5b550e` · [字段定义](../../DATASET.md)*
