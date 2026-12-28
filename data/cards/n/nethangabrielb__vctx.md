# nethangabrielb/vctx

⭐ 39 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/nethangabrielb/vctx) · [官网](https://vctx.nethangabrielb.dev/) · 个人维护

**为 Pi/Oh My Pi 编码 agent 归档旧输出的上下文管理插件**

以插件形式为 Pi 与 Oh My Pi 编码 agent 提供上下文管理：将关闭的助手轮次与工具结果以 append-only capsule 归档到本地，用 read_ref 工具按需取回原文，避免 LLM 摘要调用并保留 prompt cache 前缀。按 auto/api/local 模式在本地固定 KV 高水位门与缓存收支门之间切换，提供 /vctx 状态查看、flush 命令、缓存命中率遥测（metrics.jsonl）与零配置默认值。限制：无法完全替代内置 compaction，短会话可能成本更高。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- append-only capsule 归档关闭轮次，无需额外模型调用
- read_ref 按需检索归档的代码与工具输出
- 缓存感知的 flush 门控公式与 live cache 遥测（metrics.jsonl）
- 同时分发为 Pi 扩展与 OMP 插件（npm/marketplace）

## 适用场景

- 长会话编码 agent 超出上下文窗口时归档旧工具输出
- 降低托管 API 下的 prompt token 成本
- 恢复旧会话后继续读取已归档的工具结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # VCTX — Virtual memory for coding agents
> L5: VCTX archives older turns locally without an extra model call. Retrieve the original output with `read_ref`. Availab
> L61: In `auto` mode, local providers (`llama.cpp`, `ollama`, `vllm`, `sglang`, `lmstudio`, `basalt`, `localhost`, `127.0

## 星数曲线

```mermaid
xychart-beta
    title "nethangabrielb/vctx 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 36 --> 40
    line [37, 39]
```

2026-12-27 37 → 2026-12-28 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1b1fe9995ed3` · [字段定义](../../DATASET.md)*
