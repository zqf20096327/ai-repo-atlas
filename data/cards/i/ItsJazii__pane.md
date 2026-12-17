# ItsJazii/pane

⭐ 102 · Rust · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/ItsJazii/pane) · [官网](https://trypane.xyz) · 个人维护 · 中文 README

**把 24 个 AI 订阅用量聚合到 Windows 托盘的追踪器**

OpenUsage 的 Windows 移植版，用 Tauri v2（Rust 核心 + TypeScript UI）实现的系统托盘应用。它读取本机已有的 CLI 登录凭据文件（如 Claude Code、Codex CLI 的 token 文件）或用户粘贴的 API key，定期调用各家厂商的用量 API，展示会话余量、周窗口重置、额度余额与消耗节奏投影，并扫描本地请求日志按实时模型价格折算今日/30 天花费。数据全部本地处理，无账号；自动更新带签名校验。安装提供 winget、PowerShell 脚本、.exe 安装包与源码构建（Node.js 20+、Rust、VS C++ Build Tools）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本机 CLI 凭据文件自动发现已登录的 AI 工具账户，支持多账户分卡
- 定期调用各厂商官方用量端点，带重置窗口消耗速率投影与 Windows 通知
- 扫描本地请求日志并按实时价格表（LiteLLM / models.dev / OpenRouter 等）折算美元/token 花费
- 提供英文/中文/俄文界面与签名自动更新

## 适用场景

- 同时订阅多个 AI 编码工具时统一查看剩余额度与重置时间
- 追踪各模型今日/30 天的 token 与美元消耗
- 在额度耗尽前收到节奏告警，避免任务中断

## 场景标签

 · 领域:开发者工具/AI 用量管理

## 证据(README 行号)

> L5: **Pane tracker: all your AI plans and subscriptions in one Windows tray.**
> L11: Pane is the OpenUsage port for Windows: a free
> L112: **2. Asking the vendors.** Every few minutes, each provider's token is sent

## 星数曲线

```mermaid
xychart-beta
    title "ItsJazii/pane 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 90 --> 103
    line [91, 93, 92, 93, 94, 96, 97, 99, 100, 101, 102, 102]
```

2026-11-18 91 → 2026-12-17 102（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ce014bff274b` · [字段定义](../../DATASET.md)*
