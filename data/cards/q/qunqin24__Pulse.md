# qunqin24/Pulse

⭐ 715 · Swift · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/qunqin24/Pulse) · [官网](https://qunqin24.github.io/Pulse/) · 个人维护 · 中文 README

**在屏幕边缘显示 87+ AI 编码工具用量与重置时间的 macOS 监视器**

开源免费的桌面监视应用，运行于屏幕边缘浮轨或菜单栏，读取 Claude Code、Codex、GitHub Copilot 等 87 个 AI 编码服务的用量配额与重置时间，数据来自服务自身 API、编辑器会话、本地语言服务器或用户提供的密钥。功能包括用量环、燃尽率预测、54 个本地客户端的 token 花费统计（按公开 API 价率换算多币种）、服务状态页监测与故障通知。提供 macOS dmg 与 Windows 预览版安装包，无 Pulse 账号与服务端，凭据加密存于本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监视 87 个 AI 编码服务的配额、重置时间与燃尽率预测
- token 花费统计按公开 API 价率折算多币种（含人民币/新台币等）
- 44 个服务商状态页监测与故障通知，支持 --json 脚本输出与自定义扩展
- 无账号无服务器，密钥本地加密，6 种界面语言

## 适用场景

- 同时使用多个 AI 编码订阅时查看各服务剩余配额
- 预测重置周期内是否会触达用量上限
- 统计团队或个人在 AI 工具上的 token 花费
- 监控 AI 服务商是否出现故障

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L122: ## Supported Providers & Data Routes
> L139: Pulse reads usage through a service’s own API, an editor session, a local language server or a key you provide. Ch
> L143: - **No Pulse account, no Pulse server** — your Mac talks to the services you use, under your own logins.

## 星数曲线

```mermaid
xychart-beta
    title "qunqin24/Pulse 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 675 --> 719
    line [678, 679, 681, 683, 688, 691, 697, 698, 700, 701, 704, 706, 705, 706, 707, 711, 712, 713, 712, 713, 716, 715]
```

2026-12-03 678 → 2027-01-01 715（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3d0e18c5e2d5` · [字段定义](../../DATASET.md)*
