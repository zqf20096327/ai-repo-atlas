# loayabdalslam/NeuroOS

⭐ 75 · TypeScript · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/loayabdalslam/NeuroOS) · 个人维护

**以 agent 为核心的本地桌面操作环境：14 个应用由一个 agent 循环驱动**

基于 Electron+React+TypeScript 的单用户桌面环境，内置 14 个应用（聊天、文件、终端、浏览器、笔记本、P2P 邮件、自动化画布、记忆图谱等）运行在同一内核上；一个 AgentService 循环驱动全部界面，通过 46 个内置工具（分 8 类）以策略门控方式操作系统，每项工具支持 auto/ask/deny 权限。状态以本地 JSON 文件存储，无账号与遥测，密钥存于系统钥匙串。面向想用 agent 实际操作文件、终端和浏览器的开发者、科研人员与本地化偏好者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 AgentService 循环驱动聊天、笔记、自动化、插件与 ACP agent 等全部界面
- 46 个内置工具跨 8 个类别，每个工具有 auto/ask/deny 策略门控与内联审批卡
- 本地优先：状态为可读 JSON，无数据库、无账号、无遥测、无云记忆
- 支持 TypeScript 工具、无构建步骤插件与通过 stdio 接入任意 ACP agent 进程

## 适用场景

- 让 agent 实际操作文件系统、shell 和浏览器并保留审批记录
- 在单一工作区集中管理资料、笔记、笔记本、记忆与草稿供 agent 读取
- 在本机离线运行邮件、发布与记忆功能，不依赖云端账号

## 场景标签

`AI 助手` `知识库管理` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: Neuro OS is not a chat window with a sidebar. It is a small operating environment: a simulated
> L51: - **One agent, every surface.** The same `AgentService` loop powers chat, notebook cells,
> L57: - **The agent acts, you approve.** 46 built-in tools across eight categories, each with an explicit

## 星数曲线

```mermaid
xychart-beta
    title "loayabdalslam/NeuroOS 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-10", "2026-11-11", "2026-12-02", "2026-12-04"]
    y-axis "stars" 69 --> 76
    line [70, 73, 74, 75, 75]
```

2026-11-01 70 → 2026-12-04 75（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f3a140743ea6` · [字段定义](../../DATASET.md)*
