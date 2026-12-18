# NadirRouter/NadirClaw

⭐ 664 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/NadirRouter/NadirClaw) · [官网](https://getnadir.com) · 组织维护

**自托管 LLM 路由器：按提示复杂度分流降本**

自托管的 OpenAI 兼容代理，本地监听 8856 端口。机制为三步级联：约 10ms 嵌入分类器预测可胜任的最小模型并优先路由；规则式启发验证器对低成本回答评分（拒绝/截断/JSON 失败）；低于 τ=0.80 阈值时自动升级到下一档模型。附带成本追踪 CLI、上下文压缩、回退链、会话模型固定与 SSE 流式支持。面向个人开发者自托管使用；商用需通过官网获取商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Route-Verify-Escalate 级联：便宜模型先行，评分不足自动升级
- OpenAI 兼容 drop-in 代理，适配 Claude Code、Cursor、Codex 等客户端
- 三级/N 级 YAML 路由配置、可插拔分类器与级联规则引擎
- 本地运行，API key 不离开本机，附带 savings CLI 成本追踪

## 适用场景

- 让简单编码请求走廉价或本地模型，复杂请求走高端模型以降低 API 开销
- 为 Claude Code/Codex/Cursor 等工具接入统一的本地路由代理
- 需要模型故障时自动回退链与每请求成本统计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8:  NadirClaw routes every prompt to the cheapest model that can reliably answer, verifies the
> L39: - **Drop-in proxy** — works with any OpenAI-compatible tool
> L44: > **Your keys. Your models. No middleman.** NadirClaw runs locally and routes directly to providers. No third-party

## 星数曲线

```mermaid
xychart-beta
    title "NadirRouter/NadirClaw 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-18"]
    y-axis "stars" 663 --> 668
    line [667, 666, 667, 666, 665, 664, 664]
```

2026-11-19 667 → 2026-12-18 664（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8bee5abf6cc8` · [字段定义](../../DATASET.md)*
