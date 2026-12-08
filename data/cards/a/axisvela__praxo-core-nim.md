# axisvela/praxo-core-nim

⭐ 3 · Nim · MIT · 推送 2026-12-06 · [GitHub](https://github.com/axisvela/praxo-core-nim) · [官网](https://axisvela.github.io/praxo-core/languages/nim/) · 组织维护

**Nim 版可嵌入 AI agent 框架，带策略/工具/检查点**

PRAXO-CORE 的 Nim 语言实现（v0.8.0，MIT 许可），提供原生 agent loop、上下文压缩、内存存储、路径策略、检查点白名单、工具调用解析，以及可选的 agent 工具选择、PII 脱敏、结构化输出、调用限制与人工审批中断。内置 OpenAI 兼容、Anthropic、Gemini 模型适配器与 MCP 客户端、检索器、子 agent 委派。目前无已发布包，需按源码说明构建；通过 11 组共享一致性向量测试，但明确声明不代表完全对等或生产就绪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生 agent loop 与检查点白名单、会话保存恢复
- OpenAI 兼容/Anthropic/Gemini 模型适配器，支持 SSE 流式重组
- human-in-the-loop 写工具人工审批与身份-策略绑定示例
- MCP 客户端（transport seam）与 OpenTelemetry/Harmovela 事件 sink

## 适用场景

- 在 Nim 项目中嵌入带策略与检查点的 agent 运行时
- 需要人工审批关键写操作的工作流
- 多 provider 回退、重试与流式输出的 agent 会话管理

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PRAXO-CORE is an embeddable, MIT-licensed agent framework. This package is its native Nim Core with source tag `nim/
> L34: No published package is available. Follow the source build instructions in `language/nim/README.md`.

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-nim 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `62af9246220d` · [字段定义](../../DATASET.md)*
