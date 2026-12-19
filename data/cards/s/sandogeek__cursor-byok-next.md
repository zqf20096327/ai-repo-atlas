# sandogeek/cursor-byok-next

⭐ 27 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/sandogeek/cursor-byok-next) · 个人维护 · 中文 README

**让 Grok Build（原 Cursor）接入自选模型 API 的本地接管工具**

以 Rust 实现的本地接管代理，配 NSH 桌面 UI：通过本地 CA 与 settings.json 托管，把 Grok Build（原 Cursor）的请求改指到用户配置的模型 API 网关。提供多 key 轮换、/models 发现、Chat Completions/Responses/Anthropic 协议适配、SQLite 调用日志与本地 token/费用统计面板。API key 存本地 providers.json，CA 私钥不出本机。Beta 阶段配置格式与数据目录在版本间不稳定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地代理接管 Grok Build 的模型请求，支持自配网关与 base URL
- 多 key 轮换、/models 发现及三种协议适配器
- SQLite 记录每次调用，本地计算 token 用量、缓存命中率与估算成本
- 停止接管时先清理 settings.json 再停代理，避免指向失效端口

## 适用场景

- 在 Grok Build 中使用自己配置的模型 API 网关而非内置服务
- 本地统计和审计 LLM 调用的 token 与成本
- 管理多个 API key 并轮换使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: Cursor-BYOK-Next makes Grok Build talk to a model API you configure instead of
> L33: |Providers|`apps/desktop/src/providers/`|`providers.json`, multi-key rotation, `/models` discovery, Chat Completion

## 星数曲线

```mermaid
xychart-beta
    title "sandogeek/cursor-byok-next 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 29
    line [4, 5, 11, 12, 16, 19, 21, 23, 25, 27]
```

2026-12-07 4 → 2026-12-19 27（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6fc182f0c101` · [字段定义](../../DATASET.md)*
