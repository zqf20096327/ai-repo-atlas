# DevDock-AI/claude-unlimited

⭐ 414 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/DevDock-AI/claude-unlimited) · [官网](https://github.com/DevDock-AI/claude-unlimited#readme) · 组织维护

**为 Claude Code 多账号轮换的本地代理与仪表盘**

本地运行的代理层：将多个 Claude 订阅、ChatGPT/Codex 订阅与 Anthropic API 密钥汇成一个池，在请求间自动切换账号，使 Claude Code 会话不因用量上限中断；Codex 账号经协议转换后可作为 Claude 模型的后端。提供本地仪表盘展示用量、成本与活动日志，凭据存于系统密钥库，无云端组件。安装脚本支持 macOS/Linux/Windows，要求 Python 3.10+、git 与 claude CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号池在请求间自动轮换，会话不中断
- Codex 账号转换为 Anthropic API 形状供 Claude Code 使用
- 本地仪表盘展示用量、成本、模型分布与活动日志
- 凭据存于 OS 密钥库（Keychain/Secret Service/DPAPI），无遥测

## 适用场景

- Claude Code 会话中一个账号用量耗尽时自动切到下一个
- 混合使用订阅与 API 密钥并按优先级调度
- 本地查看各账号用量与成本统计

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Claude Unlimited pools your Claude (Pro · Max · Ultra), ChatGPT/Codex, and Anthropic API accounts
> L83:       │   ANTHROPIC_BASE_URL=http://127.0.0.1:4317
> L97: - **No account. No sign-up. No cloud component.** There is no Claude Unlimited server. It

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/claude-unlimited 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 352 --> 419
    line [357, 359, 361, 362, 363, 364, 366, 368, 378, 380, 383, 386, 388, 390, 394, 397, 400, 407, 406, 411, 413, 414, 414]
```

2026-11-24 357 → 2026-12-23 414（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2c88e53ba674` · [字段定义](../../DATASET.md)*
