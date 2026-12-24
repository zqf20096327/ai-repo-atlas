# william-ricchiuti/OpenCode-goal-plugin

⭐ 293 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/william-ricchiuti/OpenCode-goal-plugin) · [官网](https://www.npmjs.com/package/opencode-goal-plugin) · 个人维护

**OpenCode 的 /goal 会话插件：无人值守推进目标并留证**

为 OpenCode 提供的 /goal 命令插件：设定目标后由 agent 持续工作，直到报告完成声明、阻塞或触及设定的轮次/时间/ token /费用上限；可选开启独立校验器，以只读子会话复查完成声明。工程上采用原子写入、追加式生命周期账本与会话租约实现 fail-closed 持久化。注意：项目处于仅维护模式，OpenCode 2.2.1+ 已内置 /goal；插件在 2.2.1+ 上会接管同名命令，可通过改 commandName 并存。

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

- fail-closed 持久化：原子写入、append-only 账本、按会话租约防多进程冲突
- 可选独立校验器（completionAudit）：只读子会话复查完成声明，默认关闭
- 可配置轮次、时间、token 与费用上限，支持多目标与有序序列
- 同一核心适配 OpenCode 1 与 2，支持 Linux/macOS/Windows

## 适用场景

- 让 OpenCode agent 无人值守完成长时间编码任务并要求给出核查证据
- 为目标执行设置轮次/时间/成本硬上限
- 需要独立审计 agent 完成声明的自动化流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: A `/goal` command for OpenCode: set an objective, walk away, and the plugin keeps the agent working until it says th
> L10: > **Maintenance only.** OpenCode ships its own `/goal` as of v2.2.1 (2026-10-29, #59437). On 2.2.1 and later, use t
> L65: OpenCode installs npm plugins itself from your config, so there is nothing to `npm install`. Add the plugin **with 

## 星数曲线

```mermaid
xychart-beta
    title "william-ricchiuti/OpenCode-goal-plugin 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-17", "2026-12-24"]
    y-axis "stars" 288 --> 294
    line [289, 290, 291, 290, 291, 292, 293, 293]
```

2026-11-25 289 → 2026-12-24 293（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5b6163d37b17` · [字段定义](../../DATASET.md)*
