# nethangabrielb/vctx

⭐ 44 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nethangabrielb/vctx) · [官网](https://vctx.nethangabrielb.dev/) · 个人维护

**给 Pi/OpenCode/OMP 编码 agent 提供本地上下文归档与按需取回**

VCTX 是面向 Pi、Oh My Pi、OpenCode 与 TypeScript 库的编码 agent 上下文管理插件：以追加式胶囊将较早的助手回合及工具结果本地归档，不调用额外模型做摘要；通过 read_ref 工具按需将归档输出取回对话，并依据模型派生的缓存价格在收益门槛触发 flush。提供缓存命中率遥测、空结果显式通知、会话恢复兼容等机制。默认无需配置，开发使用 Node.js 22.19+ 与 pnpm；基准测试为作者自测数据。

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

- 本地归档较早回合，read_ref 按需取回原始工具输出
- 基于模型派生价格的缓存盈亏门槛与安全上限控制 flush
- metrics.jsonl 记录缓存命中率遥测
- 通过 pi install / npm 发布，支持 Pi、OMP、OpenCode 三个宿主

## 适用场景

- 长会话编码时控制上下文窗口与提示缓存成本
- 需要回看早期工具输出原文时按 ID 取回
- 使用本地推理后端时以固定 KV 高水位门控管理上下文

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: # VCTX — Virtual memory for coding agents
> L5: VCTX archives older turns locally without an extra model call. Retrieve the original output with `read_ref`. Availab
> L68: In `auto` mode, local providers (`llama.cpp`, `ollama`, `vllm`, `sglang`, `lmstudio`, `basalt`, `localhost`, `127.0

## 星数曲线

```mermaid
xychart-beta
    title "nethangabrielb/vctx 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 36 --> 45
    line [37, 39, 42, 43, 44, 44]
```

2026-12-27 37 → 2027-01-02 44（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8a0e24b3b9ba` · [字段定义](../../DATASET.md)*
