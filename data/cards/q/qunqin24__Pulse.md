# qunqin24/Pulse

⭐ 713 · Swift · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/qunqin24/Pulse) · [官网](https://qunqin24.github.io/Pulse/) · 个人维护 · 中文 README

**屏幕边缘监控 AI 编码工具用量额度的 macOS 菜单栏应用**

常驻屏幕边缘浮动栏/菜单栏的用量监控工具，聚合 87 个 AI 编码服务（Claude Code、Codex、Grok Build、GitHub Copilot、Kimi Code 等）的额度余量，以圆环呈现；数值读取服务自身报告的用量端点或本机凭据，不做猜测，不设自有账号或服务器。附带燃烧率预测、token 消费计价、服务状态通知、用量回顾卡片及电池/CPU/GPU 等系统指标。提供 macOS dmg 安装包与 Windows 预览版，可用 Xcode + Rust 从源码构建。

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

- 87 个 AI 编码服务的用量圆环聚合，数值取自服务自身报告
- 无自有账号/服务器，凭据留在本地并加密
- 燃烧率预测、token 消费按公开 API 价格计价、多币种估算
- 可从源码构建：Xcode（macOS 26 SDK）+ Rust

## 适用场景

- 同时使用多个 AI 编码订阅时盯住剩余额度，避免撞限
- 统计本机各 AI 客户端的 token 消费与花费
- 收到服务商故障或额度重置的通知

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L6:  A free, open-source macOS monitor that sits on the edge of your screen and shows every AI coding limit at a glance.
> L24: - **Eighty-seven services at a glance** — Claude Code, Codex, Grok Build (formerly Cursor), GitHub Copilot, Antigra
> L115: 87 services, each read the way the product itself works — its own usage endpoint, the editor's login, a local lang

## 星数曲线

```mermaid
xychart-beta
    title "qunqin24/Pulse 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 668 --> 717
    line [672, 675, 678, 679, 681, 683, 688, 691, 697, 698, 700, 701, 704, 706, 705, 706, 707, 711, 712, 713, 712, 713]
```

2026-12-01 672 → 2026-12-30 713（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3e8957cd4ab5` · [字段定义](../../DATASET.md)*
