# YoutscheenDerEchte/levity

⭐ 5 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/YoutscheenDerEchte/levity) · 个人维护 · 中文 README

**VS Code 插件：可视化查看与编排 Antigravity CLI 的子代理**

面向使用 Antigravity CLI（agy）的 VS Code 用户的可视化代理聊天扩展：在聊天中实时显示子代理卡片（步骤、状态、模型、token 数）、代理树状图、每次回答的配额消耗清单，支持悬停更换模型（Flash Lite/Flash/Pro）并重启代理，提供 swarm 回放时间线与异常循环看门狗。Agent Studio 用表单创建子代理并为其配置专属 MCP 服务器与技能，Team builder 以节点编辑器方式拖拽编排团队分阶段运行。通过 agy acp 的 Agent Client Protocol 通信，代理视图读取 agy 内部 brain 文件夹（非公开 API）。需自装 agy 1.5+，不随附。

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

- 聊天内实时子代理卡片与代理树状图（含嵌套代理）
- 悬停一键更换模型（Flash Lite/Flash/Pro）并重启代理
- Agent Studio 表单建子代理，Team builder 节点编辑器编排团队
- swarm 回放导出 HTML、看门狗检测代理循环/停滞/快速耗 token

## 适用场景

- 观察 agy 子代理的执行过程、成本与消息流
- 用表单和可视化面板搭建多代理团队
- 代理卡住时一键换模型重启或查看回放定位问题
- 在 VS Code 内以图形界面管理 agy 会话、MCP 服务器与插件

## 场景标签

`多智能体` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: Levity is a visual agent chat for the Antigravity CLI (`agy`) in VS Code. agy hands work to subagents, teams and swa
> L113: Levity starts `agy acp` and talks to it over the open Agent Client Protocol.

## 星数曲线

```mermaid
xychart-beta
    title "YoutscheenDerEchte/levity 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-13 4 → 2026-12-16 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9b8865ca37c8` · [字段定义](../../DATASET.md)*
