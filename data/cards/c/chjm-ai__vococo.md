# chjm-ai/vococo

⭐ 42 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/chjm-ai/vococo) · 个人维护 · 中文 README

**支持 Claude/Codex 订阅的单用户个人 AI 助理，语音通话派活与管理任务**

基于 claude-agent-sdk 构建的单用户个人 AI 助理，提供 TUI/CLI/Web（自建 PWA）多渠道共享同一主会话；语音优先（STT 按住说话、TTS 朗读、Omni 实时可打断通话）、AI/脚本定时任务、Agent 分层委托（两层/五任务上限）、Markdown 长期记忆（~/AI_BRAIN）、多供应商热切换、三档危险操作闸与手机审批。核心为 Agent 循环、后台任务引擎与每会话 git worktree 隔离。部署假定 macOS + zsh，Linux 需自行编写 systemd unit；仅本机访问，公网需配 WEB_AUTH_TOKEN。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI/CLI/Web 全端共享同一主会话，Web 为自建 PWA
- 语音优先：STT、TTS 与 Omni 实时可打断通话
- Agent 分层委托：最多两层、同链五个子任务，带回执投递
- 三档危险操作闸、手机审批、doctor 自检与看门狗

## 适用场景

- 用语音实时通话向 AI 助理派活并跟踪任务
- 定时跑 AI 或脚本任务，个人数据本地独立部署
- 多个业务 Agent 间自动派单并获取回执
- 接入 DeepSeek/Kimi 等供应商并按需切换模型

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5:  单用户个人 AI 助理 · 支持 Claude、Codex 原生和 Antigravity（agy），网页与本地数据独立部署。
> L31: - **语音优先** — 按住说话（STT）、TTS 朗读、Omni 实时免提通话（可打断）
> L174: core/                  agent 循环(claude-agent-sdk)· client 保温池 · prompt 组装

## 星数曲线

```mermaid
xychart-beta
    title "chjm-ai/vococo 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-04 42 → 2027-01-02 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e0a61238ddca` · [字段定义](../../DATASET.md)*
