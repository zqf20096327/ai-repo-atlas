# nirvanasangsara-AI/phosphor-hud

⭐ 21 · Swift · MIT · 推送 2026-12-09 · [GitHub](https://github.com/nirvanasangsara-AI/phosphor-hud) · 个人维护 · 中文 README

**macOS 菜单栏 HUD：汇总 AI 编码订阅用量与消耗速率**

以 SwiftUI 实现的常驻置顶面板，把 Claude Code、Codex、Gemini CLI、Grok、Copilot 等已安装服务用量与重置时间汇总于一处；通过读取本地 CLI 日志与令牌文件获取数据，本地计算每条配额的消耗速率与耗尽时间，并按 API 公开价目表核算订阅 ROI（等效美元与倍数），另提供 14 天用量堆叠图、GitHub PR 效率统计与账单提醒。Windows 版为 Tauri 2 外壳加 Rust 移植的核心。未做 Apple 签名与公证，首次启动需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动检测 30+ 服务的已安装 CLI、应用与日志并生成用量行
- 配额条上的消耗速率斜率与 100% 耗尽时间预测
- 按 LiteLLM 公开价目表折算订阅 ROI 与 14 天用量图
- JSON 主题系统与三种折叠模式

## 适用场景

- 同时订阅多个 AI 编码服务时集中查看剩余额度
- 预测当前会话是否会在重置前触顶
- 核算各订阅相对 API 计费的等效成本与 ROI

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L58: You're on Claude Max, ChatGPT Pro, Google AI and a couple more. Each one hides its limits on a different
> L69: - **Always on top, natively.** A SwiftUI panel with no web runtime that floats over every Space. Compact mode, opac
> L119: The privacy rules match the Mac app. Phosphor reads local files. When a CLI has already saved a token in its own f

## 星数曲线

```mermaid
xychart-beta
    title "nirvanasangsara-AI/phosphor-hud 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-20", "2026-12-25"]
    y-axis "stars" 11 --> 22
    line [12, 17, 18, 19, 20, 21, 21]
```

2026-11-28 12 → 2026-12-25 21（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `912c793a9a74` · [字段定义](../../DATASET.md)*
