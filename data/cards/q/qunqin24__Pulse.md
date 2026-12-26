# qunqin24/Pulse

⭐ 713 · Swift · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/qunqin24/Pulse) · [官网](https://qunqin24.github.io/Pulse/) · 个人维护 · 中文 README

**屏幕边缘监控 86 个 AI 编码工具用量的 macOS 应用**

开源的 macOS 菜单栏/屏幕边缘悬浮条，读取用户已登录的各 AI 编码服务（Claude Code、Codex、Grok Build、GitHub Copilot 等 86 个）的官方用量接口，以环形图展示额度与重置时间，全部显示服务自身报告的数字，估算项会标注。额外提供按公开 API 价率折算的本地 54 个客户端 token 消费统计、用量回顾卡片、44 个服务商状态页监测与额度告警通知。无自建账号与服务器，密钥加密存本机。安装需 macOS 14+，无 Apple 开发者证书首次启动需手动放行。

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

- 86 个服务的用量环，逐个读取各服务自己的用量端点或登录凭据
- 燃尽率预测：按当前消耗速度提示额度何时用尽
- 54 个本地客户端的 token 消费统计与多币种折算
- 支持左/右/顶/底停靠、菜单栏模式、折叠与全局快捷键

## 适用场景

- 同时使用多个 AI 编码订阅时统一查看剩余额度
- 在用量临近限额或重置时收到通知
- 统计本地各 AI 编码客户端的 token 花费与趋势

## 场景标签

 · 领域:开发者工具/AI 工具用量监控

## 证据(README 行号)

> L6:  A free, open-source macOS monitor that sits on the edge of your screen and shows every AI coding limit at a glance.
> L23: - **Eighty-six services at a glance** — Claude Code, Codex, Grok Build (formerly Cursor), GitHub Copilot, Antigravi
> L96: 86 services, each read the way the product itself works — its own usage endpoint, the editor's login, a local langu

## 星数曲线

```mermaid
xychart-beta
    title "qunqin24/Pulse 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 653 --> 718
    line [658, 665, 670, 672, 675, 678, 679, 681, 683, 688, 691, 697, 698, 700, 701, 704, 706, 705, 706, 707, 711, 712, 713]
```

2026-11-27 658 → 2026-12-26 713（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `273e14171881` · [字段定义](../../DATASET.md)*
