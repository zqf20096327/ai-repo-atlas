# xiao1icheng/persona-lark

⭐ 4 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/xiao1icheng/persona-lark) · [官网](https://xiao1icheng.github.io/persona-lark/) · 个人维护 · 中文 README

**在飞书里指挥本机 AI 编程工具的桥接与多角色协作中枢**

Go 编写的飞书/Lark 桥接服务，把群聊消息转为 AI 编程工具任务：支持 Codex、Claude Code 等本机工具独立运行，或接入 Persona Hub 实现开发/测试/审核多角色分工，并发数可在 1–16 调整。提供任务中途改向（/steer）、多账号限流切换、私聊拟稿、消息雷达、知识库检索与分支冲突查询。机器人走长连接，无需公网服务器；macOS/Windows/Linux 提供安装包，也可源码编译。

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

- 飞书长连接桥接，无需公网服务器，手机上确认计划与进度
- 多角色协作（开发/测试/审核）与 1–16 并发任务派发
- 多账号自动切换：限流或额度耗尽时备用账号接管，恢复后按优先级回切
- 私聊拟稿与消息雷达支持多模型顺序回退（Codex/Gemini/Claude/GLM/本地 Qwen）

## 适用场景

- 离开工位后在飞书手机端确认 AI 修复计划并改要求
- 群里的 Bug 反馈原话交给 AI 排查和复测
- 多账号额度受限时自动切换备用账号继续跑任务
- 团队知识库（飞书 Wiki/云文档）检索并附原文链接回复

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Persona Lark** 让你在飞书 / Lark 里指挥本机的 AI 编程工具。群里有人报 Bug，把原话交给 AI 排查。离开工位后，也能在手机上确认修复计划、看进度、改要求。
> L13: 用 **Codex 或 Claude Code** 就能独立运行。接入 **Persona Hub** 后，可以让开发、测试和审核分头工作。飞书机器人使用长连接，无需公网服务器。
> L146: 项目将聊天渠道、任务执行器与状态存储分开实现。目前接入的聊天平台为飞书和 Lark。更多细节见工程架构。

## 星数曲线

```mermaid
xychart-beta
    title "xiao1icheng/persona-lark 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-28 4 → 2026-12-29 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cb9161ee024e` · [字段定义](../../DATASET.md)*
