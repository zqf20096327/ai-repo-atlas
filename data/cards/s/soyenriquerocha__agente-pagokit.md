# soyenriquerocha/agente-pagokit

⭐ 75 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/soyenriquerocha/agente-pagokit) · [官网](https://tododeia.com) · 个人维护

**Claude Code 支付集成插件：分析项目并生成支付接入代码**

以 Claude Code 插件形式运行的开发者工具：扫描项目的 package.json、路由与数据库 schema，通过最多五个问题确认国家、购买者与支付轨道需求，用确定性排序引擎匹配 42 个支付服务商中的合适方案，再由 specialist 子代理生成完整集成（checkout 端点、带签名验证的 webhook、数据库迁移、客户门户、退款路径等）。核心校验、推荐与事件签名由带测试的普通程序实现，通过 PreToolUse/PostToolUse 钩子拦截不安全写入；全部本地运行，无账号、无 API key、无遥测。要求 Node.js ≥18 与 Claude Code 2.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个确定性引擎：写入拦截校验器、排序推荐函数、事件签名生成器
- 覆盖 42 个服务商、136 种支付方式、74 个国家、106 种货币
- 安全规则经 Claude Code 钩子强制拦截不安全支付代码写入
- 本地运行，无账号、无 API key、无遥测

## 适用场景

- 为应用选择并实现合适的支付服务商集成
- 在拉美等本地支付轨道市场接入 Pix、SPEI、UPI 等
- 审计已有支付集成的签名验证与重放保护配置

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **The agent that picks and implements the right payment method for your app — from your terminal, with Claude Code.*
> L42: |**Validators**|Node checks on `PreToolUse` / `PostToolUse` hooks that **block** an insecure write|The model cannot
> L125: |**4. BUILD**|The `integration-specialist` subagent writes the files, with the validators watching every write.|

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/agente-pagokit 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-16"]
    y-axis "stars" 74 --> 76
    line [75, 75]
```

2026-12-12 75 → 2026-12-16 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7c4e66e1213d` · [字段定义](../../DATASET.md)*
