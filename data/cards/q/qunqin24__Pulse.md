# qunqin24/Pulse

⭐ 712 · Swift · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/qunqin24/Pulse) · [官网](https://github.com/qunqin24/Pulse/releases/latest) · 个人维护 · 中文 README

**监测 macOS 上 85 个 AI 编码工具用量额度的边缘悬浮监视器**

一款开源 macOS 应用，驻留在屏幕边缘或菜单栏，以环形图标显示 Claude Code、Codex、GitHub Copilot 等 85 个 AI 编码服务的用量限额与重置时间。按各服务自身方式读取用量数据（官方用量端点、编辑器登录、本地语言服务器或粘贴密钥），仅显示服务上报的数字，不设自有账号与服务器，密钥加密存储在本机。附加功能包括消耗速率预测、按日/模型/代理的 Token 支出统计、44 个服务商状态页监测与多语言界面。需 macOS 14+，提供 dmg 安装包，也可用 Xcode 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 85 个 AI 编码服务用量环形显示，含限额与重置时间
- 读取服务自身上报的用量数字，估算项明确标注
- Token 支出统计（54 个本地客户端，按日/模型/代理），支持多币种
- 消耗速率预测与 44 个服务商状态页监测通知

## 适用场景

- 同时使用多个 AI 编码工具时集中监控各账户额度
- 避免编码过程中突然触发速率限制
- 统计团队或个人在不同模型上的 Token 花费
- 关注所用 AI 服务商的故障状态

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  Know how much Claude Code, Codex and Grok Build you have left — without opening a single usage page.
> L23: - **Eighty-five services at a glance** — Claude Code, Codex, Grok Build (formerly Cursor), GitHub Copilot, Antigrav
> L96: 85 services, each read the way the product itself works — its own usage endpoint, the editor's login, a local langu

## 星数曲线

```mermaid
xychart-beta
    title "qunqin24/Pulse 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 640 --> 717
    line [646, 654, 658, 665, 670, 672, 675, 678, 679, 681, 683, 688, 691, 697, 698, 700, 701, 704, 706, 705, 706, 707, 711, 711]
```

2026-11-25 646 → 2026-12-24 711（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `fc153771800e` · [字段定义](../../DATASET.md)*
