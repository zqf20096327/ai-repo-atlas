# uzairansaruzi/hermex

⭐ 2,345 · Swift · MIT · 推送 2026-12-26 · [GitHub](https://github.com/uzairansaruzi/hermex) · [官网](https://hermexapp.com/) · 个人维护

**自托管 Hermes agent 的原生 iOS/iPadOS 客户端**

Hermex 是用 SwiftUI 编写的 iPhone/iPad 应用，连接用户自行运行的 Hermes Agent 主机：可流式查看对话与工具调用、中途引导或停止运行、回答审批问题、查看 agent 修改的 Git diff，并管理会话、Bots 群聊、定时任务、看板、技能与记忆。App 本身免费无订阅无追踪，仅是客户端，不内置服务器；agent 与模型调用均在用户自己的服务器上。推送依赖可自托管的开源 relay 插件。支持 App Store 安装或 Xcode 源码构建。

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

- 流式对话：查看思考过程与工具调用，可引导/停止运行
- 直接查看 agent 修改的 Git diff 并 stage/commit/push/切分支
- 支持多服务器切换、定时 Tasks、Kanban、技能与记忆编辑
- 推送通知走可自托管的开源 relay，relay 不接触消息文本

## 适用场景

- 在手机上远程引导和监控自托管 agent 的编码任务
- 出门时接收 agent 回复完成的推送并继续对话
- 在 iPhone 上管理多个 Hermes 服务器与 Bots 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: Hermex is a native SwiftUI app for iPhone and iPad. It connects directly to a Hermes Agent host that you run. From 
> L49: Hermex is a client only. It doesn't ship, host, or provision a server. You run Hermes Agent on a machine you contro

## 星数曲线

```mermaid
xychart-beta
    title "uzairansaruzi/hermex 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1880 --> 2387
    line [1922, 1940, 1959, 1971, 1987, 2006, 2033, 2056, 2082, 2107, 2145, 2165, 2188, 2209, 2233, 2254, 2269, 2289, 2295, 2304, 2308, 2315, 2323, 2330, 2336, 2341, 2345]
```

2026-11-28 1,922 → 2026-12-27 2,345（+423）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `092c1688954d` · [字段定义](../../DATASET.md)*
