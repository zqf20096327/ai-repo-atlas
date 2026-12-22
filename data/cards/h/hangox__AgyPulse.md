# hangox/AgyPulse

⭐ 4 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/hangox/AgyPulse) · 个人维护 · 中文 README

**为 Antigravity 2.0 提供悬浮指标监控与桌面宠物的 macOS 伴侣应用**

零改动、进程外附加到 Antigravity 2.0 窗口的 macOS 原生伴侣监控：以轻量悬浮层展示生成速度（tok/s）、TTFT、Prompt Cache 命中率、模型池配额、上下文占比与 7 天用量趋势；后台安全审计烧配额时分级告警，并通过 proc_pid_rusage 监控磁盘写入以防 SSD 磨损。另提供 8 个窗角桌面宠物、会话切回时的进度摘要卡（摘要后端可复用 Antigravity/Codex 配额、OpenAI 兼容 API、Ollama 等本地服务或纯本地问答）。面向使用 Antigravity 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 悬浮水滴 HUD 实时显示 tok/s、TTFT、缓存命中率与配额
- 后台审计高耗用分级告警与 SSD 写入实时监控
- 会话切回时的 Session Recap 摘要卡，支持多种摘要后端
- 8 个窗角桌面宠物与 13 种屋顶宠物，可导入自定义皮肤

## 适用场景

- 监控 Antigravity 会话的 token 速度与配额消耗
- 发现后台安全审计异常烧配额时及时换会话
- 防止任务日志重写磨损 SSD
- 切换多会话时快速恢复上下文

## 场景标签

 · 领域:开发者工具/监控

## 证据(README 行号)

> L5: > A native macOS Liquid Glass companion for **Antigravity 2.0** — live token speed, cache, and quota visibility, plu
> L15: - **Floating Droplet & Metrics HUD**: Keep live generation speed (`tok/s`), time to first token (TTFT), Prompt Cach
> L16: - **Background Audit Alerts & SSD Write Guard**: Tiered alerts when background security reviews quietly burn extra 

## 星数曲线

```mermaid
xychart-beta
    title "hangox/AgyPulse 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ee65284a61de` · [字段定义](../../DATASET.md)*
