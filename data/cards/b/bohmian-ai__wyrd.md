# bohmian-ai/wyrd

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/bohmian-ai/wyrd) · [官网](https://docs.bohmian.ai/) · 组织维护

**给应用构建实时验证层：声明要求并核对 AI/系统行为**

Wyrd 提供开源组件用于构建验证系统：以 YAML 声明服务与 Verifier（文本检查、AI judge 等），应用在执行中或持续运行时发送结果，获得带证据与理由的 pass/fail 判定。数据面 Bifrost 将遥测与证据存入可 SQL 查询的存储，声明存于 Postgres，证据存对象存储。提供 Python/Rust/TypeScript SDK、CLI、MCP 与 HTTP 接口，面向同一服务器。面向需要验证 AI/agent 行为的开发团队；要求 PostgreSQL 16、Python 3.11，README 示例使用 OpenAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 应用可在实时路径中获取逐条要求的、带证据的验证判定
- YAML 声明带版本化，支持 CLI wyrd declare 与代码内声明
- 数据面 Bifrost 将遥测、数据与证据以 SQL 可查询方式保存
- Python/Rust/TypeScript SDK、CLI、MCP 与 HTTP 调用同一服务器

## 适用场景

- 客服 agent 回复送达客户前先按退款政策核验
- 在 CI 中为 prompt 变更建立版本化验证声明
- 对已部署模型做运行时监控与持续验证
- 对长时程 agent 运行与漂移做判定与证据留存

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L19: Live verification puts the verdict before the decision. Your application asks Wyrd whether what it is about to do m
> L71:  Use case: Agent evaluation
> L79:  Your app, CI, and your coding agent call one Wyrd server. CI and your app declare Services and Verifiers; your app

## 星数曲线

```mermaid
xychart-beta
    title "bohmian-ai/wyrd 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-22", "2026-12-23"]
    y-axis "stars" 8 --> 37
    line [10, 11, 12, 13, 14, 20, 25, 29, 30, 32, 34, 35, 35]
```

2026-11-24 10 → 2026-12-23 35（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e20e0538d9b5` · [字段定义](../../DATASET.md)*
