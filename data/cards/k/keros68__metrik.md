# keros68/metrik

⭐ 115 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/keros68/metrik) · 个人维护 · 中文 README

**桌面组件集中查看多个 AI 编程 Agent 的配额与 Token 用量**

基于 Tauri 2 的本地桌面应用，从本机各 Agent 的会话日志解析 Token 消耗，从官方接口读取剩余配额与重置时间，无云端服务；提供配额卡片、低余额系统通知、26 周热力图、按项目归集的会话明细与成本估算，支持 CSV 导出与 --quota-json 命令行输出。数据库不写入提示词与回复正文。支持 Windows、macOS 与 Ubuntu 24.04；构建需 Node.js 22+ 与 Rust 1.90+，暂不支持 Gemini CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从本机日志解析用量，配额取自各 Agent 官方接口，无云端服务
- 支持约 18 种 Agent（ChatGPT/Codex、Claude、GLM、Kimi、Grok 等）的配额读取
- 多设备同步：经坚果云/OneDrive/Syncthing 共享文件夹合并统计事件
- 提供 CSV 导出与 --quota-json 命令行出口供脚本消费

## 适用场景

- 同时使用多个 AI 编程订阅时集中查看剩余额度与重置时间
- 额度快用完时接收系统通知提醒
- 按项目统计 Token 成本并导出报表

## 场景标签

 · 领域:开发者工具/AI Agent 用量监控

## 证据(README 行号)

> L7: **在一个桌面组件里查看多个 AI 编程 Agent 的剩余额度、重置时间和本地 Token 用量。**
> L9: Metrik 是基于 Tauri 2 的桌面应用，支持 Windows、macOS 与 Ubuntu 24.04 x86_64。用量从本机日志解析，配额取自各 Agent 官方接口，无云端服务。
> L29: ## 支持的 Agent

## 星数曲线

```mermaid
xychart-beta
    title "keros68/metrik 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-13", "2026-12-26", "2026-12-28"]
    y-axis "stars" 109 --> 116
    line [110, 111, 112, 113, 114, 115, 115]
```

2026-11-29 110 → 2026-12-28 115（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `71e247febaa0` · [字段定义](../../DATASET.md)*
