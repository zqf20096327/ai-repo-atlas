# ellingtonsp/hermit

⭐ 17 · Swift · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ellingtonsp/hermit) · 个人维护

**Hermes Agent 的 iPhone/iPad/Mac 原生客户端**

Hermit 是 Hermes Agent 的原生客户端，覆盖 iPhone、iPad 与 Mac（Mac Catalyst 同一代码构建）。它把每个 Hermes profile 呈现为消息式收件箱中的机器人，提供流式回复、群聊、推送通知、Live Activities、待审批卡片、模型切换与上下文用量显示。应用通过 Tailscale 连接用户自建的 Hermes 实例，无托管后端；对设备为只读设计，配置改动写回 Hermes 本身。Mac 端通过 Xcode 构建或下载磁盘镜像更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 消息式收件箱聚合所有 Hermes profile，支持群聊、置顶与未读管理
- 审批卡片显示具体命令，支持远程推送确认与中途停止
- 模型切换器与上下文窗口用量显示（85% 变红）
- 通过 Tailscale 连接自托管 Hermes，无公共互联网暴露

## 适用场景

- 在手机上远程查看和操控自托管 Hermes Agent 的对话与任务
- 外出时通过推送审批 Agent 的命令请求
- 在 Mac/iPad 大屏上用多栏界面管理多个机器人会话

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Hermit is a native client for Hermes Agent on iPhone, iPad
> L8: The app talks to your own Hermes install over Tailscale. There's no hosted backend, and nothing is
> L31: Hermit runs on iPad and as a native Mac app, from the same code. On wide screens the inbox stays on the left

## 星数曲线

```mermaid
xychart-beta
    title "ellingtonsp/hermit 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 17
    line [6, 9, 10, 9, 10, 14, 16, 16]
```

2026-12-16 6 → 2027-01-02 16（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `edc70c7ef53e` · [字段定义](../../DATASET.md)*
