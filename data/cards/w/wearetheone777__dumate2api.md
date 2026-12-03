# wearetheone777/dumate2api

⭐ 68 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/wearetheone777/dumate2api) · [官网](https://github.com/wearetheone777/dumate2api#readme) · 个人维护 · 中文 README

**把五个国内 AI 编程上游统一转成 OpenAI/Anthropic/Google 三协议 API 的网关**

以 Node 实现的 API 网关：将百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 五条通道统一转换为 OpenAI/Anthropic/Google 兼容端点（含 Codex CLI 0.155+ 的 Responses 线格式），按模型名前缀显式路由，未知前缀返回 400。凭证自持，五条通道均不需要官方客户端；附带网页管理端，提供账号管理、签到、积分明细、用量统计与请求日志。默认使用网页凭证链路，桌面后端链路仅 Windows 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五条上游通道 → 三协议（OpenAI/Anthropic/Google）+ Responses 线格式
- 模型名前缀分流路由，未知前缀 400 不静默回落
- 网关只用 Node 内置模块，凭证自持、无需官方客户端
- 网页控制台：仪表盘、账号管理、签到、积分明细、用量统计

## 适用场景

- 让 Codex CLI、Claude Code 等客户端接入国内编程助手通道
- 集中管理多账号的签到、积分与用量统计
- 在无 GUI 的环境（Docker）中运行多协议 API 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **五条上游 → 三协议网关。** 把百度搭子（DuMate）、千问办公、TRAE Work、Qoder、WorkBuddy 统一转成 **OpenAI / Anthropic / Google 兼容 API**，供 Codex 
> L26: - **五通道前缀分流** —— 靠模型名前缀显式路由，未知前缀直接 400，不静默回落

## 星数曲线

```mermaid
xychart-beta
    title "wearetheone777/dumate2api 星数(近 22 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03"]
    y-axis "stars" 10 --> 73
    line [18, 19, 20, 15, 22, 23, 24, 31, 34, 39, 40, 41, 42, 43, 45, 48, 54, 55, 59, 60, 62, 68]
```

2026-10-31 18 → 2026-12-03 68（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `0e044199de3a` · [字段定义](../../DATASET.md)*
