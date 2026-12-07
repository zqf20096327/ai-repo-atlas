# pungme/superagent-desktop

⭐ 40 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/pungme/superagent-desktop) · [官网](https://superagent.computer) · 个人维护

**给 Claude Code/Codex/Antigravity 用的开源 Mac 桌面 GUI**

一个免费开源的 macOS（Apple Silicon）桌面应用，为 Claude Code、OpenAI Codex 和 Google Antigravity 提供 GUI 运行环境：聊天面板旁内置可被 agent 驱动的真实浏览器与流式 iOS Simulator，每个对话在独立的 git 分支副本中工作，Conductor 主聊天可并行调度多个 agent 并管理提问、审查与合并确认。全部在本地运行，复用用户已有的 agent 订阅，不需要 API key；另提供 iPhone/iPad 配套应用，通过端到端加密的 relay 同步对话。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude Code、Codex、Antigravity 三种 agent，可按聊天切换
- 内置真实浏览器与 iOS Simulator，agent 可直接操作
- Conductor 主聊天并行管理多个 agent，各自独立 git 分支
- iPhone/iPad 配套应用，端到端加密 relay 同步

## 适用场景

- 在桌面 GUI 中同时运行多个 AI 编码 agent 并行开发
- 让 agent 操作真实浏览器和 iOS 模拟器并实时观察
- 通过手机远程查看和回应 agent 的提问

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A free, open-source Mac app for Claude Code , OpenAI Codex and Google Antigravity : a desktop GUI where your AI cod
> L72: — Claude Code, Codex or Antigravity, switchable per chat. No middleman server, no API key, no
> L73: AI of its own — and the whole app is open source, so you can read exactly how it

## 星数曲线

```mermaid
xychart-beta
    title "pungme/superagent-desktop 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-07"]
    y-axis "stars" 32 --> 41
    line [33, 36, 37, 38, 39, 40, 40]
```

2026-11-07 33 → 2026-12-07 40（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `563cd5404eb7` · [字段定义](../../DATASET.md)*
