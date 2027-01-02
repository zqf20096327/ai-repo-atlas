# kontext-security/kontext

⭐ 235 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kontext-security/kontext) · [官网](https://kontext.security) · 组织维护

**AI agent 运行时安全工具：策略前置审批与授权台账**

在 AI agent 与其调用的工具之间部署本地策略层：在支持的动作执行前评估策略，可阻止破坏性命令、敏感文件访问、生产系统操作、凭证访问与数据导出，并将决策与结果记录到本地授权台账。支持观察模式先行运行、就绪后切换强制模式。无包装命令，安装一次后照常使用 agent。macOS 经 Homebrew 安装，Windows 提供发布 zip；决策路径保持在本地，托管部署可导出脱敏记录到组织仪表盘。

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

- 动作执行前的本地策略评估与强制拒绝
- 授权台账记录 agent、会话、动作、策略决策与结果
- 观察模式先行，支持向强制模式分阶段推进
- kontext doctor 诊断 hook、守护进程健康与导出积压

## 适用场景

- 在 agent 执行危险命令前按策略拦截
- 事后追溯某次 agent 操作由哪条策略放行
- 安全团队在组织内统一分发与审计 agent 策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L20: **Kontext puts local policy between AI agents and the tools they call.** It
> L45: Kontext currently supports **Claude Code, Claude Cowork, Codex, Cursor, and
> L181: Enforcement is intentionally limited to event surfaces where the agent waits

## 星数曲线

```mermaid
xychart-beta
    title "kontext-security/kontext 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-31", "2027-01-02"]
    y-axis "stars" 233 --> 236
    line [235, 234, 235, 235]
```

2026-12-04 235 → 2027-01-02 235（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5e03eabfebe2` · [字段定义](../../DATASET.md)*
