# SteelUnion/dsh-confirm-gate

⭐ 100 · JavaScript · MIT · 推送 2026-11-01 · [GitHub](https://github.com/SteelUnion/dsh-confirm-gate) · [官网](https://github.com/SteelUnion/dsh-confirm-gate#readme) · 组织维护 · 中文 README

**DSH 智能体插管插件：按轮计数持续操作，超限需用户确认**

面向 DeepSeek Harness（DSH）的运行时插件：对改变状态的持久操作按轮计数，读文件/搜索不计。预算分三级提醒——前 10 次注入提醒让模型回来询问，11–14 次注入停止指令，第 15 次实际拦截工具并等待用户输入确认词释放整轮。可通过读取会话权限状态在沙箱/只读模式下自动让位，支持会话中途热切换权限模式无需重启。以 npm 包形式安装，零外部依赖，预算参数与确认词均可配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按轮持久操作计数：三级提醒（提醒→停止指令→拦截）
- 支持权限模式热切换（full→workspace-write→read-only→full），无需重启
- 读操作永不计数，仅统计改变状态的操作
- 可配置 freeLimit/hardLimit/confirmWord，零外部依赖

## 适用场景

- 授予智能体完全权限时防止无界试错烧光 token 预算
- 让模型在 N 次写入操作后主动询问再继续
- 离开键盘时防止模型循环重写同一文件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L99: A runtime plugin for DeepSeek Harness. It keeps a **per-turn counter of persistent operations**, injects a stop ins
> L101: > **Compatibility** — built and verified against DSH `0.2.0-rc.2`; the peer range is `>=0.2.0-rc.2`, so it also lo

## 星数曲线

```mermaid
xychart-beta
    title "SteelUnion/dsh-confirm-gate 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-12-04", "2026-12-05"]
    y-axis "stars" 15 --> 108
    line [22, 29, 42, 101, 100, 100]
```

2026-10-31 22 → 2026-12-05 100（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6a1c0822760c` · [字段定义](../../DATASET.md)*
