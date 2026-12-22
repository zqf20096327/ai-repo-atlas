# demeyer1/Autobot

⭐ 26 · Shell · MIT · 推送 2026-12-15 · [GitHub](https://github.com/demeyer1/Autobot) · [官网](https://demeyer1.github.io/Autobot/) · 个人维护

**面向 Mac 用户的 ChatGPT/Codex 语音代理框架**

AutoBot 是一个 MIT 许可的开源 agent harness，运行在本机 ChatGPT 或 Codex 的本地 Project 内，围绕模型添加操作规则、磁盘层级记忆、任务检查点与独立验证器。用户可语音委派长时任务，中断后从检查点恢复，并通过五阶段证据流程与生产者/验证者分离来核验完成情况。它依赖宿主应用的 Voice、Goals 与 Computer Use 能力，受账户套餐、地区与权限限制，本身不是模型或聊天界面。提供发布包下载与本地 CLI 命令。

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

- 五阶段完成流程（research_complete 到 rendered_readback_verified）与独立验证器标签
- 磁盘上的层级记忆与持久检查点，中断任务可恢复
- 六个可移植技能（含 Slack/Messages 收件分诊、Delegate and Verify）
- 隐私分区（PRIVATE/FAMILY_FRIENDS/WORK/SHARED）操作规则

## 适用场景

- 用语音把会议准备、收件箱分诊等任务委派给 Mac 上的 ChatGPT
- 长时任务中断后从检查点恢复继续执行
- 要求外部写入操作经过渲染结果核验的工作流

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L75: AutoBot is an agent harness, not a separate model, chatbot, or agent gateway. It depends on current ChatGPT and Cod
> L158: An agent harness supplies the operating rules, memory, tools, state and verification around a model. AutoBot adds 

## 星数曲线

```mermaid
xychart-beta
    title "demeyer1/Autobot 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-10", "2026-12-22"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-23 24 → 2026-12-22 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7567678ba968` · [字段定义](../../DATASET.md)*
