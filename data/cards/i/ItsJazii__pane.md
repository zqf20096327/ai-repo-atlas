# ItsJazii/pane

⭐ 101 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/ItsJazii/pane) · [官网](https://trypane.xyz) · 个人维护 · 中文 README

**Windows 托盘聚合各 AI 订阅用量与限额的追踪器**

OpenUsage 的 Windows 移植版，以 Tauri v2（Rust 核心 + TypeScript UI）实现的系统托盘应用。读取本机已有 CLI/编辑器的登录凭证文件或用户粘贴的 API key，定期调用各厂商自身的 usage API，展示会话余量、周窗口、余额与重置时间；扫描本地请求日志按实时模型单价计算花费，并按消耗速率给出用尽前的 pace 预警与 Windows 通知。数据全部留在本地，无账号，仅上报匿名更新检查与每日统计。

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

- 支持 24 个 provider 的凭证发现与用量 API 接入，多账号各自成卡
- 扫描本地 CLI 日志，按每日刷新的模型价格表计算 Today/30 天花费
- 基于重置窗口的 pace 投影与 amber/red 状态条、一次性 Windows 通知
- Claude 与 Codex 支持银行化重置额度的一键领取

## 适用场景

- 同时订阅多个 AI 编码工具时在一个托盘查看各自余量与重置时间
- 在额度用尽前收到 pace 预警，避免任务中途撞墙
- 按模型查看今天/30 天的本地请求花费与 token 量

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L11: Pane is the OpenUsage port for Windows: a free
> L100: Pane is a small Tauri v2 app: a Rust core doing the data work, a vanilla
> L112: **2. Asking the vendors.** Every few minutes, each provider's token is sent

## 星数曲线

```mermaid
xychart-beta
    title "ItsJazii/pane 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 91 --> 103
    line [93, 92, 93, 94, 96, 97, 99, 100, 101, 102, 101, 101]
```

2026-11-24 93 → 2026-12-23 101（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8d1a65ca8aed` · [字段定义](../../DATASET.md)*
