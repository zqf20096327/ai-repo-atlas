# PeterCha90/tarry

⭐ 4 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/PeterCha90/tarry) · [官网](https://tarry.here) · 个人维护

**个人 AI 助手：在自家 PC 上运行 Claude Code/Codex/Ollama 并整理为待办/书签/日程**

运行于用户自有 PC 的单人助手：以装有 AI 引擎（Claude Code、Codex 或 Ollama）的电脑作为核心机，手机或其他 PC 通过聊天发起请求，结果自动归类保存为待办、书签、日历事件和笔记。功能包括 Google 日历双向同步、Gmail 草拟（需用户确认后发送）、记忆图谱、生成式 UI 卡片与按引擎的用量/成本统计。提供 macOS/Windows 桌面端与 iOS/Android 应用；免费且无订阅，模型费用由用户自己的 API key 承担；Gmail 目前仅限 Google 测试账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨设备共享聊天记录，核心 PC 关机时请求排队等待
- 每引擎可配置模型与思考等级，API key 仅存本地钥匙串
- Google 日历双向同步与 Gmail 草拟（确认卡片后发送）
- 从源码构建需 Node 24、pnpm 11、Docker、Supabase CLI 与 Rust

## 适用场景

- 在手机上给主 PC 发消息安排待办和日程
- 把聊天中收到的链接自动归类为书签
- 用已有的 Claude Max/Ultra API 额度驱动助手

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L11:  Chat from your phone or any PC, and Tarry runs the AI already installed on your main PC,
> L34: |`🤖 AI engines`|Runs Claude Code, Codex or Ollama installed on the core PC, with model and thinking level per engin
> L47: The **core PC** is the one machine that runs the AI engines and keeps the memory. Other devices sign in to the same

## 星数曲线

```mermaid
xychart-beta
    title "PeterCha90/tarry 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-28 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `3dc9c6ec2718` · [字段定义](../../DATASET.md)*
