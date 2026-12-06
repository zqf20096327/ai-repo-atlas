# snchimata/tokenfold

⭐ 636 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/snchimata/tokenfold) · 个人维护

**为 LLM 应用提供本地无损上下文压缩的 SDK/CLI/代理**

在本地对文本、JSON、grouped context 及 provider 请求进行可逆的列式折叠，以适应 token budget，配合 checkable receipts、budget guards 和 optional recoverable pruning（省略行存储在 local $tf_ref 句柄后）。Python 是主要的入门路径，同时提供 TypeScript SDK、Rust core、CLI、stdio MCP server 和 loopback proxy 用于兼容 OpenAI 的客户端。Opt-in Select 组件（149.6M-parameter scorer，CPU/FP32 或 CUDA/BF16）根据查询相关性对 context groups 进行排序；需要明确的同意和 provisioning，在失败的 fits 上进行 checked access reject。基准测试结果是 saved fixtures，而非普遍的保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fit() 工作流，包含 receipts，BudgetUnmetError/BudgetIndeterminateError 防护，以及可选的可恢复剪枝
- 五种接口：Python SDK、TypeScript/Node、Rust core、CLI (cargo) 以及用于兼容 OpenAI 客户端的本地代理
- 通过 Claude Code 或手动注册的 stdio MCP server，带有用于 Git/diffs/build/test 输出的预配置过滤器
- 对 OpenAI, o200k_base accounting 和 option for exact lossless JSON recovery 进行精确的 encoding counts

## 适用场景

- 通过有损压缩 schema、日志和 API 响应，将其适配到 LLM 上下文窗口中
- 通过 tokenfold mcp serve 向编码代理提供压缩功能
- 在 OpenAI 兼容客户端前运行本地代理，以压缩 provider 负载
- 在不更改应用程序代码的情况下，减少大型 JSON 有效负载的 token 成本

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L9:  Python-first SDK. TypeScript alongside it. Rust at the core.
> L137: |Proxy|`cargo install tokenfold-proxy`|Existing OpenAI-compatible clients|
> L7:  Tokenfold Select brings query-aware relevance ranking to your LLM context. Fit complete context groups to a token b

## 星数曲线

```mermaid
xychart-beta
    title "snchimata/tokenfold 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 47 --> 689
    line [100, 101, 132, 159, 191, 229, 260, 290, 319, 349, 378, 395, 414, 440, 472, 492, 514, 479, 495, 573, 631, 636, 636]
```

2026-11-06 100 → 2026-12-06 636（+536）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `69881df49fa7` · [字段定义](../../DATASET.md)*
