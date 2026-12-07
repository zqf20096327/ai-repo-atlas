# ItsJazii/pane

⭐ 97 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/ItsJazii/pane) · [官网](https://trypane.xyz) · 个人维护 · 中文 README

**Windows 托盘应用：聚合跟踪 20+ AI 订阅的用量与花费**

基于 Tauri v2（Rust 核心 + TypeScript UI）的 Windows 系统托盘应用，为 OpenUsage 的 Windows 移植。它读取本机各 AI CLI/编辑器已有的登录凭据文件，定期调用各厂商自己的用量接口，把 Claude、Codex、Copilot、Grok 等订阅的会话额度、周窗口、余额与重置时间汇总为一张张用量卡片；并扫描本地请求日志按模型计价，生成今日/30 天花费环形图与按消耗速率的额度预警。全部数据留在本机，无账号。安装方式为 winget、PowerShell 脚本或 .exe 安装包，另可从源码构建。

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

- 支持 24 个 provider：读取各 CLI 凭据文件并调用厂商用量 API
- 本地日志按实时模型价格计价，生成花费环形图与按模型分解
- 多账号支持（CLAUDE_CONFIG_DIR / CODEX_HOME 分目录）
- 基于消耗速率的额度投影预警与 Windows 通知

## 适用场景

- 同时订阅多个 AI 编码工具时在一个托盘里查看剩余额度
- 重置窗口结束前收到"将耗尽"预警，避免任务中断
- 按模型统计本地 CLI 请求折算的 API 花费

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L11: Pane is the OpenUsage port for Windows: a free
> L154: ## Providers (24 and counting)
> L156: |Provider|How Pane connects|

## 星数曲线

```mermaid
xychart-beta
    title "ItsJazii/pane 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-20", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 80 --> 98
    line [81, 87, 88, 89, 91, 93, 92, 93, 94, 96, 97, 97]
```

2026-11-07 81 → 2026-12-07 97（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `25ee37802643` · [字段定义](../../DATASET.md)*
