# zenolore/quoly-ai

⭐ 4 · Rust · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/zenolore/quoly-ai) · [官网](https://quoly-ai.luforge.com) · 个人维护 · 中文 README

**多 AI 平台用户的本地网关：聚合额度、自动签到、统一端点**

基于 Tauri 2 的桌面程序，把 WorkBuddy、TRAE、Qoder、MiniMax 四个平台的多个账号额度聚合成一个 OpenAI 格式本地端点（127.0.0.1:17860/v1）；账号额度耗尽或限流时自动轮换到池内其他账号，并每天自动完成各平台签到与任务积分领取。内置 25 种 AI 编程工具的 MCP/Skills 配置一键写入、本地 SQLite 用量台账；凭据加密存于系统钥匙串，无遥测。Windows/macOS/Linux 提供安装包，也可从源码构建（需 Node 20+、Rust 1.77+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四平台 117 个可用账号、87 个模型聚合为一个 OpenAI 格式本地端点
- 账号自动轮换：限流账号按平台给出的恢复时刻冷却
- 每日自动签到与任务积分领取（含连签/补签/抽奖等 WorkBuddy 活动）
- 凭据存系统钥匙串、网关仅监听本机、无上报端点

## 适用场景

- 写代码时单一账号额度用完被迫中断，想自动切到其他账号
- 多个平台账号每天手动签到太繁琐，想自动领积分
- 多个 AI 编程客户端想共用一套统一 API 配置
- 想本地记录每次请求的 token 与积分消耗

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **把四个 AI 平台的额度合成一个端点，写代码时不再被额度打断**
> L43: Base URL:  http://127.0.0.1:17860/v1
> L78: - **MCP 与 Skills 管理** — 25 种 AI 编程工具的配置一键写入，不用手工改 JSON

## 星数曲线

```mermaid
xychart-beta
    title "zenolore/quoly-ai 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a21cc0a95129` · [字段定义](../../DATASET.md)*
