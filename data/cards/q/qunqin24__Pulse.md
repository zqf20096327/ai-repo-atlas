# qunqin24/Pulse

⭐ 712 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/qunqin24/Pulse) · [官网](https://qunqin24.github.io/Pulse/) · 个人维护 · 中文 README

**macOS 屏幕边缘监控 80+ AI 编码工具用量的开源工具**

原生 Swift/SwiftUI 的 macOS 菜单栏/屏幕边缘应用，为 Claude Code、Codex、Grok Build 等 86 个 AI 编码服务显示用量环形图。通过服务自身的用量端点、编辑器登录凭据或本地语言服务器读取数据，仅展示服务上报的真实数字，估算会标注。提供用量卡片、燃尽预测、菜单栏仪表、按 API 价格折算的 token 花费统计与用量年度回顾。无自有账号与服务器，密钥本地加密保存；支持 6 种语言，通过 DMG 安装包或源码构建分发。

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

- 86 个 AI 编码服务的用量环形图，读数来自服务自身上报
- 无自有账号/服务器，密钥本地加密，用量记录不外传
- 燃尽预测与用量重置通知、44 个服务状态页监控
- 54 个本地客户端的 token 花费统计，可按公开 API 价格折算

## 适用场景

- 同时使用多个 AI 编码工具时一眼查看剩余额度
- 在达到限流前收到用量预警通知
- 按天/模型统计本地 AI 客户端的 token 花费

## 场景标签

 · 领域:开发者工具/AI 工具监控

## 证据(README 行号)

> L6:  A free, open-source macOS monitor that sits on the edge of your screen and shows every AI coding limit at a glance.
> L97: 86 services, each read the way the product itself works — its own usage endpoint, the editor's login, a local langu

## 星数曲线

```mermaid
xychart-beta
    title "qunqin24/Pulse 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 661 --> 717
    line [665, 670, 672, 675, 678, 679, 681, 683, 688, 691, 697, 698, 700, 701, 704, 706, 705, 706, 707, 711, 712, 713, 712]
```

2026-11-28 665 → 2026-12-27 712（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e23817cf8e58` · [字段定义](../../DATASET.md)*
