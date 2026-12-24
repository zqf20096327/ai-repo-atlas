# serhatandic/kuvo

⭐ 77 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/serhatandic/kuvo) · [官网](https://kuvo.run/code) · 个人维护

**给个人与团队在 Mac/服务器上托管具名 AI 编码代理的桌面应用**

Kuvo Code 是基于 GPUI 的原生桌面应用（macOS/Linux/Windows），将编码代理会话按项目组织，提供变更检查、文件浏览、终端、浏览器面板与群聊式 bot 管理。每个 bot 有名字、职责、定时唤醒与记忆；代理可操作浏览器、经 SSH 接入其他机器、在后台 box 中持续运行会话。模型通过订阅登录、API key 或免费模型接入；opencode 为其未经修改的内置编码代理之一。源码为 PolyForm Noncommercial 许可，不接受外部 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 具名 bot：各有职责、定时唤醒、群聊沟通、记忆学习
- 多代理并存：opencode 内置，Claude Code、Codex、Cursor、Grok、Antigravity 按各自方式并排运行
- 代理可操作浏览器：打开页面、读取、点击、输入、滚动
- 跨机器会话：SSH 添加电脑，后台 box 在应用关闭后继续运行

## 适用场景

- 让 bot 持续维护构建健康或定时发送晨会汇总
- 在同一界面管理多个项目的代理会话与 Git 变更
- 在自有服务器/Mac 上托管 bot，本机关闭后继续运行
- 让代理自主浏览网页并执行操作

## 场景标签

`多智能体` `编码 Agent` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L10: Kuvo Code is a native harness for coding agents that works with any
> L27: - **Bots.** AI teammates with a name, a look and one job each, like keeping

## 星数曲线

```mermaid
xychart-beta
    title "serhatandic/kuvo 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-24"]
    y-axis "stars" 75 --> 78
    line [76, 77, 77]
```

2026-11-25 76 → 2026-12-24 77（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `30c686a84df8` · [字段定义](../../DATASET.md)*
