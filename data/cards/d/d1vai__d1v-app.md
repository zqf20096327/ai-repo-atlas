# d1vai/d1v-app

⭐ 10 · Swift · MIT · 推送 2026-12-26 · [GitHub](https://github.com/d1vai/d1v-app) · [官网](https://www.d1v.ai) · 个人维护

**把多个编码 Agent 集中在一个原生桌面应用里运行管理**

面向 Mac 与 Windows 的原生应用，检测本机已安装的编码 Agent（Claude Code、Codex、Copilot 等九种）并复用其登录状态，统一会话窗口、审批、变更面板与终端；侧栏用量卡片显示各账号套餐限额，会话中可随时切换模型。无已装 Agent 时可用自带 API key 接 OpenAI/Anthropic 兼容服务或 Ollama、LM Studio 本地服务器。本地会话由内置的 Rust 守护进程 d1vd 承载，窗口关闭后仍运行；iOS/iPadOS 客户端仅连接 d1v.ai 云项目，不运行本地会话，需要账号。Windows 版为未签名预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个应用内运行九种已安装的编码 Agent，统一窗口、审批与终端
- 侧栏用量卡片汇总各 Agent 套餐的 5 小时/7 天限额与剩余额度
- 会话中可跨 Agent 搜索并切换模型（含自有 API key 与本地服务器）
- 会话由 Rust 守护进程 d1vd 承载，窗口关闭后继续运行

## 适用场景

- 在统一界面里使用已付费的多个编码 Agent 并监控各套餐用量
- 对话中途切换到另一 Agent 或本地模型而不丢上下文
- 关闭窗口后让编码任务继续在后台运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: D1V finds the agents already installed on your computer and uses the sign-in you have there.
> L57: No agent installed? Use your own key with a service that speaks the OpenAI or Anthropic API, or
> L69: On iPhone and iPad, D1V works with your cloud projects on d1v.ai and

## 星数曲线

```mermaid
xychart-beta
    title "d1vai/d1v-app 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `029527324703` · [字段定义](../../DATASET.md)*
