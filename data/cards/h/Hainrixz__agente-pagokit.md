# Hainrixz/agente-pagokit

⭐ 72 · JavaScript · MIT · 推送 2026-10-25 · [GitHub](https://github.com/Hainrixz/agente-pagokit) · [官网](https://tododeia.com) · 个人维护

**为开发者挑选并生成支付集成的 Claude Code 插件**

以 Claude Code 插件形式运行的支付集成工具：扫描项目技术栈，询问国家、买家与付费模式三问，用确定性排序引擎从 42 个服务商、136 种支付方式中匹配方案，再生成完整纵向集成——前端、checkout 端点、带验签的 webhook、数据库迁移、退款路径与审计日志。验签等安全逻辑由本地 Node 进程组成的校验器强制执行，不符合规则的写入被直接拦截。全部本地运行，无账号、无 API key、无遥测；要求 Node.js ≥ 18 与 Claude Code 2.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 42 个服务商、136 种支付方式、74 国覆盖的目录与排序引擎
- PreToolUse/PostToolUse 钩子校验器拦截不安全支付代码写入
- 确定性事件签名器：对任意服务商生成有效、伪造、重放三类测试事件
- 全部本地运行，无账号、无 API key、无遥测

## 适用场景

- 为应用接入 Stripe、Mercado Pago、Lemon Squeezy 等支付服务
- 拉美等市场需要 Pix、SPEI 等本地支付轨道的选型
- 审计现有支付集成的验签、重放保护与密钥配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **The agent that picks and implements the right payment method for your app — from your terminal, with Claude Code.*
> L42: |**Validators**|Node checks on `PreToolUse` / `PostToolUse` hooks that **block** an insecure write|The model cannot
> L125: |**4. BUILD**|The `integration-specialist` subagent writes the files, with the validators watching every write.|

## 星数曲线

```mermaid
xychart-beta
    title "Hainrixz/agente-pagokit 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-19", "2026-12-01"]
    y-axis "stars" 66 --> 73
    line [67, 68, 67, 69, 70, 71, 72, 72]
```

2026-10-29 67 → 2026-12-01 72（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `dc07fc327b94` · [字段定义](../../DATASET.md)*
