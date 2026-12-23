# luiscleto/shepherdr

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/luiscleto/shepherdr) · 个人维护

**手机端管理本地 AI 编码 agent 的 Web 界面**

Shepherdr 是 Herdr 的配套 Web 界面，运行在本机私有 HTTPS 地址上，用户可用手机查看 agent 状态（working/blocked/done 等）、读取并向终端发送按键与快捷键、接收通知、预览与下载 agent 共享的文件，以及通过双向工单回答 agent 的提问或下发任务。依赖本机运行的 Herdr 0.9.0+ 或 Herdr app；认证采用 passkey 信任设备机制；提供 Linux/macOS 二进制包、go install 与源码构建三种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机端查看 agent 状态并直接操作终端（读输出、发文本/快捷键）
- 双向工单系统：agent 请求决策，用户回复并注入 agent 终端
- agent 可运行 shepherdr share 共享文件供预览/下载
- passkey 信任设备登录，默认仅监听 loopback

## 适用场景

- 离开电脑时用手机监控并干预正在运行的编码 agent
- agent 被阻塞或需要决策时通过推送通知及时响应
- 在手机上查看 agent 生成的截图或文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Shepherdr lets you check and control your local Herdr workspaces, terminals, and agents from your phone. It runs on
> L21: - **Agent status** — See working, blocked, idle, done, unknown, or error (Herdr app), and spot agents that need you
> L26: - **Two-way tickets** — Answer agent questions, give agents tasks, and group tickets into projects (`shepherdr tick

## 星数曲线

```mermaid
xychart-beta
    title "luiscleto/shepherdr 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-07", "2026-12-23"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-24 24 → 2026-12-23 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `247153b73680` · [字段定义](../../DATASET.md)*
