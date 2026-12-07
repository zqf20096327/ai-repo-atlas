# uzairansaruzi/hermex

⭐ 2,082 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/uzairansaruzi/hermex) · [官网](https://hermexapp.com/) · 个人维护

**自托管 Hermes agent 的 iPhone/iPad 原生客户端**

Hermex 是 SwiftUI 编写的原生 iOS/iPadOS 应用（需 iOS 18+），连接用户自建机器上的 Hermes Agent 服务器。客户端提供流式对话、语音输入输出、会话管理与分组、bot 单聊群聊、工作区文件浏览与 Git 操作、定时任务与看板、技能/记忆编辑、推送通知与 Live Activities 等。Hermex 本身只是客户端，不含服务器；需自装 Hermes Agent 0.21.3+ 并经 Tailscale/Cloudflare Tunnel 等方式暴露 dashboard。App Store 可下载，也支持 Xcode 源码构建与模拟器测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式对话含 agent 思考与工具调用，可中途插话、审批或停止
- 工作区文件预览与 Git 暂存、提交、推送、切分支
- 推送通知经可自托管的开源 relay，relay 不接触消息文本与凭据
- 多服务器管理，会话可离线缓存

## 适用场景

- 在手机上启动和引导自托管 agent 的工作会话
- 移动端回答 agent 提问并审查其代码改动
- 管理定时任务、看板和多个服务器实例

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L26: Hermex is a native SwiftUI app for iPhone and iPad. It connects directly to a Hermes Agent host that you run. From 
> L49: Hermex is a client only. It doesn't ship, host, or provision a server. You run Hermes Agent on a machine you contro
> L5: **Run your self-hosted Hermes agent from your iPhone and iPad.**

## 星数曲线

```mermaid
xychart-beta
    title "uzairansaruzi/hermex 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1508 --> 2134
    line [1560, 1671, 1676, 1685, 1691, 1692, 1699, 1704, 1706, 1712, 1733, 1751, 1758, 1767, 1784, 1812, 1865, 1899, 1922, 1940, 1959, 1971, 1987, 2006, 2033, 2056, 2082]
```

2026-11-07 1,560 → 2026-12-07 2,082（+522）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `762b8664e655` · [字段定义](../../DATASET.md)*
