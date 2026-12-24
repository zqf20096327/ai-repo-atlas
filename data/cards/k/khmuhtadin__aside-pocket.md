# khmuhtadin/aside-pocket

⭐ 3 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/khmuhtadin/aside-pocket) · 个人维护

**在 iPhone 上远程查看和操控 Mac 端 Aside Browser agent 会话的 PWA**

在 Mac 上运行一个 Node 桥接服务，包装 Aside CLI 与其本地 daemon，通过 Tailscale 以 HTTPS 向 iPhone 提供一个 PWA；手机端可查看 agent 会话收件箱、阅读完整线程（提示、回答、工具调用、图片）、发起新任务、回复/续跑/停止会话、切换 profile、改模型，并接收 Web Push 通知。安全模型含 pairing 码、bearer token、登录白名单，任务始终以 Guard 权限运行。仅支持 macOS + iPhone，依赖未公开文档化的 Aside CLI/daemon API，Aside 更新可能使其失效。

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

- 通过 Tailscale 隧道从 iPhone 查看并操控 Mac 端 agent 会话
- 会话收件箱：搜索、置顶、归档，按项目分组
- Web Push 通知会话完成/失败/等待确认，可选 ntfy.sh 通道
- pairing 码（6 位、一次性、5 分钟过期）与 Tailscale 登录白名单的安全模型

## 适用场景

- 在手机上查看浏览器 agent 会话进度并随时回复或干预
- 会话完成或需要批准时在 iPhone 收到推送
- 用 iOS 快捷指令把分享的文本/链接发送为 Aside 新任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: Aside Pocket lets you watch and steer your Aside Browser agent sessions from your iPhone. A small Node bridge on you
> L136: - It depends on the Aside CLI and on Aside's local daemon API, neither of which is a documented public API. An Asi
> L137: - macOS only. The phone side is built and tested for iPhone.

## 星数曲线

```mermaid
xychart-beta
    title "khmuhtadin/aside-pocket 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fb2be9d16cba` · [字段定义](../../DATASET.md)*
