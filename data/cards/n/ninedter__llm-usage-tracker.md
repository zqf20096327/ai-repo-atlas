# ninedter/llm-usage-tracker

⭐ 23 · TypeScript · 推送 2026-12-12 · [GitHub](https://github.com/ninedter/llm-usage-tracker) · 个人维护

**自托管的 Claude/Grok/Codex 等用量追踪仪表盘**

自托管的多供应商 AI 用量追踪工具：将 Claude、OpenAI/Codex、Grok、Google Antigravity 的配额窗口、剩余额度和重置时间聚合到一个浏览器仪表盘，支持实时监控当前调用与工具活动、跨账号对比用量、按 Sessions/Tools/Files/Models 检索会话历史；另提供 VS Code/Antigravity IDE 扩展，在编辑器侧边栏显示配额。通过 Docker Compose 部署，设置中需为各供应商配置接入，会话以本机数据存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四供应商配额卡片：用量窗口、剩余额度与重置时间
- Monitor 实时显示当前调用与工具活动流
- Analytics 按周期对比配额、token 与工具调用
- VS Code 兼容编辑器侧边栏扩展显示配额

## 适用场景

- 同时用多个 AI 编码账号时在一个页面查看剩余配额
- 实时观察当前 agent 正在执行的调用与工具
- 对比不同账号/供应商的历史会话与 token 消耗
- 在编辑器里直接查看各供应商额度

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: How much of your AI quota is left? Which agent is working right now? LLM Usage Tracker brings **Claude, OpenAI/Codex
> L19: docker compose up -d --build
> L26: Open **Monitor** to see current calls and tool activity. The strip across the top keeps each provider’s quota visib

## 星数曲线

```mermaid
xychart-beta
    title "ninedter/llm-usage-tracker 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-16", "2026-12-27", "2026-12-30"]
    y-axis "stars" 18 --> 24
    line [19, 21, 22, 23, 23]
```

2026-12-01 19 → 2026-12-30 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ec24f05f6835` · [字段定义](../../DATASET.md)*
