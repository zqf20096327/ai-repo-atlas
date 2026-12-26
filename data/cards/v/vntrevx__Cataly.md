# vntrevx/Cataly

⭐ 45 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vntrevx/Cataly) · [官网](https://cataly.dev) · 个人维护

**把本机 OMP 编码代理接入 Discord/Telegram/Slack 的桥接程序**

单一二进制程序，在本机运行一个 hub 进程，把用户的 OMP（oh-my-pi）会话暴露到 Discord、Telegram 或 Slack：聊天消息作为任务请求，OMP 会话执行后把结果、文件、截图回传频道。提供权限审批卡片、`#cataly-ops` 实时状态面板、语音通话（经 Twilio 等电话网关）、SSH 远程机器执行、GitHub 仓库/PR 等自定义任务。运行原版 OMP 不打补丁，要求 OMP 19.1.1+。语音与电话功能默认关闭，通话费用由用户自己的账号承担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Discord/Telegram/Slack 消息驱动的本机 OMP 会话桥接
- 审批卡片与问题卡片：风险操作等待用户点击确认
- 单个签名二进制，自动更新并在新版本无响应时回滚
- SSH 管控多台自有机器，离线时等待、上线后继续

## 适用场景

- 在手机聊天软件里远程指挥家里的编码代理干活
- 通过审批卡片控制代理执行删改、发布等风险操作
- 给代理分配频道/类别任务并用面板查看运行状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Cataly is one small program that puts your own OMP on
> L79: 2. **Your OMP does the work.** Cataly answers through one long-running OMP session.
> L43: - **OMP as it ships.** Cataly runs stock OMP with no patches, so OMP updates reach

## 星数曲线

```mermaid
xychart-beta
    title "vntrevx/Cataly 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 42 --> 46
    line [43, 45, 45]
```

2026-12-23 43 → 2026-12-26 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b268c4e3c92b` · [字段定义](../../DATASET.md)*
