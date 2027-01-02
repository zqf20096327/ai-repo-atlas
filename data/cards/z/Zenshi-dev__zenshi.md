# Zenshi-dev/zenshi

⭐ 95 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Zenshi-dev/zenshi) · [官网](https://github.com/Zenshi-dev) · 个人维护 · 中文 README

**跨平台桌面编程 Agent：多模型路由、故障切换与多 Agent 协作**

面向 Windows/macOS/Linux 的桌面编程 Agent，用户打开项目、选择模型、审查并回滚改动。关键机制包括：多 provider 路由组在超时/限流时自动切换备份端点，同一 provider 可保存多个密钥；跨项目会话消息（只读消息与需审批的 Tasks）；会话内 subagents 与基于共享看板和 Git worktree 的 Swarm 多 Agent 模式；Computer Use 受控桌面操作；插件市场、TypeScript 扩展、skills 与 MCP 服务器支持。安装方式为下载安装包或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 路由与密钥故障切换，超时/限流时回退备份端点
- 跨项目会话通信与基于 Git worktree 的 Swarm 多 Agent 协作
- 文件编辑提供 diff 审查、回退到早期回合、还原预览
- 插件市场、TypeScript 扩展、skills 与 MCP 服务器支持

## 适用场景

- 用一个桌面客户端接入多个模型 provider 并自动故障切换
- 在多个项目会话间互发消息协调 API 与客户端的修改
- 用 Swarm 在共享看板上并行执行多 Agent 编码任务
- 在执行每步改动前审查 diff 并按需回滚

## 场景标签

`编码 Agent` `多智能体` `模型网关` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A desktop coding agent for Windows, macOS and Linux. Open a project, choose a model, and review the changes before 
> L40: Zenshi supports OpenAI Chat and Responses, Anthropic Messages, Gemini, and compatible endpoints. You can keep sever
> L34: For a short parallel job inside one conversation, use **subagents**. For a team with a shared board and separate Gi

## 星数曲线

```mermaid
xychart-beta
    title "Zenshi-dev/zenshi 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2027-01-01 52 → 2027-01-02 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `d2ca8b51b097` · [字段定义](../../DATASET.md)*
