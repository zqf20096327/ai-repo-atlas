# lthoangg/OpenAgentd

⭐ 228 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/lthoangg/OpenAgentd) · [官网](https://openagentd.dev) · 个人维护

**本地运行的桌面编码 agent：可视化每次工具调用与 diff**

运行在本机桌面的开源编码 agent 应用：给定文件夹和任务后自动规划、读写代码、运行测试；用户可实时查看每次工具调用、代码 diff 与费用统计。模型接入方式包括自己的 API key、ChatGPT 登录、GitHub Copilot 或 Grok Build 订阅，以及 Ollama/LM Studio 本地服务器；会话记录保存在本地。支持多 agent 分工、计划审批、/btw 侧问、手机端远程查看与 CLI/CI 脚本化运行。支持 macOS(Apple Silicon)、Debian/Ubuntu、Windows 及源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化每次工具调用、代码 diff 与终端命令执行
- BYOM 模型接入：API key/ChatGPT/Copilot/Grok 订阅/Ollama/LM Studio
- 多 agent 分工：将子任务交给独立会话的副本执行
- Usage 标签按 workspace/session/model/tool 统计花费与 token

## 适用场景

- 让 agent 在本地仓库自动完成改代码并跑测试的任务
- 审批 agent 的修改计划并逐段评论
- 在手机上跟进家中电脑上的 agent 会话
- 用 CLI 把 agent 接入 CI 流程

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: **OpenAgentd is an open-source coding agent that runs on your own computer and shows its work.** Give it a folder a
> L53:  Bring your own models

## 星数曲线

```mermaid
xychart-beta
    title "lthoangg/OpenAgentd 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 217 --> 229
    line [218, 219, 220, 221, 222, 225, 226, 227, 228, 228]
```

2026-12-02 218 → 2026-12-31 228（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5b5bf9156b4f` · [字段定义](../../DATASET.md)*
