# OrellBuehler/play-console-mcp

⭐ 11 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/OrellBuehler/play-console-mcp) · [官网](https://www.npmjs.com/package/@orellbuehler/play-console-mcp) · 个人维护

**给 AI agent 接入 Google Play Console 的 MCP 服务器**

以 MCP 服务器形式把 Google Play Developer API 与 Play Developer Reporting API 封装为工具，供 AI agent 调用，覆盖用户评论的读取与回复、应用包上传与版本发布、分阶段灰度控制、商店列表编辑、订阅与订单/退款管理、开发者账号权限，以及崩溃/ANR/内存/电池指标查询。默认只读，写操作需 GOOGLE_PLAY_ALLOW_WRITES，删除与资金类操作还需 GOOGLE_PLAY_ALLOW_DESTRUCTIVE；工具声明 readOnlyHint 等注解，并对不可信文本做标注以应对提示注入。提供 npx、预编译二进制与 Rust 源码三种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 评论读取回复、发布/灰度、内购订单退款、崩溃与 ANR 指标查询等工具集
- 默认只读，写与破坏性操作分别由两个环境变量分级开启
- 工具声明 readOnlyHint/destructiveHint 等注解，返回文本标注为不可信
- 单二进制分发，提供 npx、GitHub Releases 二进制、cargo 源码三种安装方式

## 适用场景

- 让 agent 分析本周 Play Store 评论并起草回复
- 发布新版本并以分阶段灰度推进，崩溃率异常时回滚暂停
- 查询崩溃率对比与异常指标时间线
- 管理订阅目录、订单退款与开发者账号权限

## 场景标签

 · 领域:开发者工具/应用发布运维

## 证据(README 行号)

> L7: MCP server for the **Google Play Console** that exposes the official
> L26: > **The server is read-only by default.** Write tools (review replies, release, rollout, tester,

## 星数曲线

```mermaid
xychart-beta
    title "OrellBuehler/play-console-mcp 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-25"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-16 11 → 2026-12-25 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `75c917e6056f` · [字段定义](../../DATASET.md)*
