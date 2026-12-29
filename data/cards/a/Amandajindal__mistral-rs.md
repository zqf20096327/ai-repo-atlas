# Amandajindal/mistral-rs

⭐ 437 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Amandajindal/mistral-rs) · [官网](https://amandajindal.github.io/mistral-rs/) · 个人维护

**Windows 10/11 本地运行量化 Mistral 模型的推理服务**

面向 Windows 开发者的本地 LLM 推理服务：通过 mistralrs-server 加载 GGUF 量化权重并启动服务器，提供 OpenAI 兼容的本地端点，编辑器与内部工具可直连 localhost 调用；配套 mistralrs-cli 的 chat 子命令做快速验证，--port/--model-id/--max-seqlength 等参数控制端口、模型与显存占用；MIT 许可，模型权重许可另计，版本间行为与参数可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mistralrs-server 一条命令启动本地服务并指向 GGUF 量化权重
- 提供 OpenAI 兼容端点，客户端直连 localhost
- mistralrs-cli chat 子命令用于快速验证
- --list-models 输出用于记录交接的检查点信息

## 适用场景

- 在 Windows 工作站本地服务量化模型供内部文档搜索调用
- 团队通过本地端点接入编码助手，避免云端往返
- 在不同端口同时启动两个服务器对比量化级别

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: Mistral Rs - Local LLM Serving for Windows 10/11
> L25: Most mornings I start the server with a single `mistralrs-server` call pointing at a GGUF file, then leave it runni

## 星数曲线

```mermaid
xychart-beta
    title "Amandajindal/mistral-rs 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 12 --> 475
    line [50, 192, 257, 373, 437, 437]
```

2026-12-24 50 → 2026-12-29 437（+387）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c08bbb36759a` · [字段定义](../../DATASET.md)*
