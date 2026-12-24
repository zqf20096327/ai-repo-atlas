# Dqz00116/opencode-solo

⭐ 34 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Dqz00116/opencode-solo) · 个人维护 · 中文 README

**为 OpenCode 用户提供闭环多 agent 编排配置**

面向 OpenCode v2.5+ 用户的 agent 配置集：主控 agent `solo` 将任务分派给 `explore`（只读检索）、`editor`（受限编辑）与 `verify`（对抗性盲验证）三个子 agent，各 agent 隔离上下文，闭合判定基于真实命令输出与磁盘变更。全部基于 OpenCode 原生工具运行，可零依赖安装；另提供可选的 Bun 插件，增加沙箱、危险操作确认、sessionID 修复与磁盘 diff 凭据四个运行时钩子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- solo 主控 + explore/editor/verify 三子 agent 的闭环控制架构
- verify 以信息屏障实现盲对抗验证（Author != Judge）
- 可选零工具插件提供沙箱、git 操作确认与 SHA-256 磁盘凭据
- 纯原生 OpenCode 工具，可零依赖部署

## 适用场景

- 在 OpenCode 中以多 agent 分工方式完成代码修改任务
- 对 agent 编辑结果做独立的对抗性验证
- 限制子 agent 的写入范围与危险 git 操作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Closed-loop multi-agent control architecture for opencode.
> L62: **Prerequisites:** OpenCode `v2.5+` (and Bun `1.3+` if enabling the optional plugin).

## 星数曲线

```mermaid
xychart-beta
    title "Dqz00116/opencode-solo 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-09", "2026-12-24"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-25 32 → 2026-12-24 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b7f10f0c3f99` · [字段定义](../../DATASET.md)*
