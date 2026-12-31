# mishgoldenberg/claude-mods

⭐ 14 · TypeScript · MIT · 推送 2026-11-10 · [GitHub](https://github.com/mishgoldenberg/claude-mods) · 个人维护

**给 Claude Code 加面板与安全护栏的插件集合**

一组 Claude Code 插件，基于函数钩子 API（hook 事件拦截 prompt、tool 调用与回合）运行，共 11 个独立 mod：mod-manager 统一安装管理，context-keeper 显示上下文占用并写检查点，usage-meter 显示套餐限额与消耗速率，activity 展示当前执行动作，guardrails 拦截危险命令（rm -rf、force-push、.env 读写等），另有通知、提示词改写、命令面板等。九个 mod 不调用模型，两个调用且可关闭。需 Claude Code 2.1.286 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 hook 拦截每次 tool 调用，可拒绝或改写事件
- guardrails 预设规则拦截 rm -rf、force-push、密钥文件读写等操作
- 九个 mod 不调用模型，token 消耗为零；两个模型调用可关闭
- 提供 mod-manager 面板与四种预设（Safety/Essentials/Zero tokens/Everything）

## 适用场景

- 监控 Claude Code 的上下文窗口与套餐限额消耗
- 拦截不想让 agent 执行的破坏性命令
- 长任务结束时接收系统级通知与审批等待提醒
- 在 /clear 或 /compact 后恢复会话检查点

## 场景标签

 · 领域:开发者工具/LLM 生态

## 证据(README 行号)

> L19: **claude-mods** is a set of small plugins that open that box. Each mod is a standalone Claude Code plugin built on 
> L68: **What a mod sees.** Each mod registers hooks on engine events. A `tool.call` hook sits in front of every tool the 

## 星数曲线

```mermaid
xychart-beta
    title "mishgoldenberg/claude-mods 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `463f83c98634` · [字段定义](../../DATASET.md)*
