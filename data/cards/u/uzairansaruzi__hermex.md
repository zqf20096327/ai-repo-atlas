# uzairansaruzi/hermex

⭐ 2,336 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/uzairansaruzi/hermex) · [官网](https://hermexapp.com/) · 个人维护

**自托管 Hermes agent 的原生 iOS/iPadOS 客户端**

Hermex 是用 SwiftUI 编写的 iPhone/iPad 原生应用，连接用户自建的 Hermes Agent 服务器。功能覆盖流式对话、审批应答、语音输入播报、会话管理（分支/导出/离线缓存）、与 bot 单聊和群聊、工作区文件与 Git 操作、定时任务与看板、技能与记忆开关、推送通知与灵动岛实时活动、多服务器切换。客户端本身不托管服务端，需自行安装并暴露 Hermes Agent 仪表盘，可通过 Tailscale Serve、Cloudflare Tunnel、私有网络或局域网接入。App Store 分发，也可用 Xcode 从源码构建。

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

- 流式对话：查看思考与工具调用、审批请求、选择模型与推理档位
- 会话工作台：搜索/分支/导出/离线缓存、Git 状态与提交推送
- 定时任务、看板、技能与记忆管理
- 推送通知经可自托管的开源中继，中继不接触消息内容

## 适用场景

- 在手机上远程操控与跟进自托管 agent 的运行
- 通过语音与 agent 对话并听取回复
- 移动端审阅 agent 的文件改动并提交 Git 变更
- 多服务器环境下切换管理多个 Hermes 实例

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Run your self-hosted Hermes agent from your iPhone and iPad.**
> L26: Hermex is a native SwiftUI app for iPhone and iPad. It connects directly to a Hermes Agent host that you run. From 
> L49: Hermex is a client only. It doesn't ship, host, or provision a server. You run Hermes Agent on a machine you contro

## 星数曲线

```mermaid
xychart-beta
    title "uzairansaruzi/hermex 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1761 --> 2381
    line [1812, 1865, 1899, 1922, 1940, 1959, 1971, 1987, 2006, 2033, 2056, 2082, 2107, 2145, 2165, 2188, 2209, 2233, 2254, 2269, 2289, 2295, 2304, 2308, 2315, 2323, 2330]
```

2026-11-25 1,812 → 2026-12-24 2,330（+518）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7840dab6d9da` · [字段定义](../../DATASET.md)*
