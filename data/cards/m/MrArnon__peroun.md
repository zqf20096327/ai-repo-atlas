# MrArnon/peroun

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/MrArnon/peroun) · [官网](https://github.com/MrArnon/peroun/releases/latest) · 个人维护

**在单窗口并排运行多个 AI agent 会话的桌面客户端**

以 Rust 编写的本地优先桌面应用：把各项目的 agent 会话集中在一个可搜索、可恢复的窗口中，支持最多四窗格并排、每个会话在独立 git worktree 中运行、会话需要输入时发系统通知。内置会话转录查看、文件查看器与编辑器、Changes 视图中的 git 暂存与提交、终端、MCP 服务器与插件管理、连接配置（API key/网关/订阅登录）。依赖用户已安装的 agent 程序，数据全部留在本机、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全部 agent 会话集中一处，全文搜索并按项目分组、可恢复
- 每个会话可运行在独立 git worktree，支持最多四窗格并排
- 运行任何符合 Agent Client Protocol 的已安装 agent 程序
- 本地优先、无遥测，密钥存于系统钥匙串

## 适用场景

- 同时并排运行多个 agent 会话处理不同项目任务
- 集中检索与恢复散落各项目的历史 agent 会话
- 在桌面端管理 agent 的插件、MCP 服务器与登录连接
- 在会话中直接完成代码改动审查与 git 提交

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Peroun is a light, fast desktop app for running many AI agent and model sessions side by side.
> L40: - **Other agents.** Run any installed agent program that speaks the Agent Client Protocol in the
> L11: run in its own git worktree, and Peroun tells you when one needs you. It is written in Rust, starts

## 星数曲线

```mermaid
xychart-beta
    title "MrArnon/peroun 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `bb069a147811` · [字段定义](../../DATASET.md)*
