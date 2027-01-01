# nethangabrielb/vctx

⭐ 44 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nethangabrielb/vctx) · [官网](https://vctx.nethangabrielb.dev/) · 个人维护

**为 Pi/OpenCode 等编码 agent 提供本地虚拟内存与上下文归档**

VCTX 是一个面向编码 agent 的上下文管理插件：将较早的对话轮次与工具输出以 capsule 形式归档到本地磁盘（append-only），不调用额外模型做摘要；通过 read_ref 工具按需取回原始输出，并按模型缓存价格推导 flush 时机以利用 prompt cache。支持 Pi、Oh My Pi、OpenCode 三个宿主及 TypeScript 包 pi-vctx/core，提供 /vctx 状态、flush、manifest 等命令与环境变量配置。基准基于旧引擎且对比未测量回答质量；短会话可能成本更高，内置压缩仍可能在极端情况下运行。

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

- append-only capsule 归档旧轮次，无需摘要模型调用
- read_ref 按需取回归档的工具输出与代码
- 基于模型缓存价格的 flush 决策与本地固定 KV 双门控
- metrics.jsonl 记录缓存命中率遥测

## 适用场景

- 长会话编码 agent 超出上下文窗口时归档旧工具输出
- 降低托管 API 的 prompt 输入成本
- 恢复历史 Pi 会话时保持归档可读

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: VCTX archives older turns locally without an extra model call. Retrieve the original output with `read_ref`. Availab
> L67: In `auto` mode, local providers (`llama.cpp`, `ollama`, `vllm`, `sglang`, `lmstudio`, `basalt`, `localhost`, `127.0

## 星数曲线

```mermaid
xychart-beta
    title "nethangabrielb/vctx 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 36 --> 45
    line [37, 39, 42, 43, 44]
```

2026-12-27 37 → 2027-01-01 44（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8edc8adb1b25` · [字段定义](../../DATASET.md)*
