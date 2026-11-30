# kuafuai/andee

⭐ 5,630 · Kotlin · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/kuafuai/andee) · [官网](https://heyandee.com) · 组织维护 · 中文 README

**住在手机/Mac 上的个人 agent：像人一样操作任意 App**

Andee 是一个开源个人 agent，安装为 Android APK 或 Mac 应用后，通过读屏、点击、输入的方式操作设备上的任意应用，无需目标应用做集成，无需 root 或自定义 ROM。核心机制包括：主 agent 与 Mac 上的 DeepSeek Harness helper 分工处理长任务、设备本地的记忆笔记本、通知先读与按规则静默处理、密码金库由系统代填不可读回。需授予 Overlay、Accessibility、屏幕录制等权限；README 注明可花钱转账路径无防护栏，且 debug WebSocket 服务器不认证客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读屏+点击操作任意手机应用，无需应用端集成、无需 root
- 长任务交给 Mac 上的 helper agent，主对话保持进行
- 设备本地记忆笔记本与密码金库（密码不离开设备）
- 支持任意模型：可填 CodeFlying key 或切换 On-device 自备模型与语音 key

## 适用场景

- 让 agent 代为操作手机上的应用完成日常任务
- 把耗时的研究、代码仓库、文件处理任务交给 Mac 端 helper
- 自动整理通知，只一句话汇报重要事项
- 在不透露密码的前提下让 agent 代为登录

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L53: ## Andee is a personal agent
> L55: Tell it what you want. It does it on your phone and on your Mac, the way you would: it opens the app, taps, types,
> L82: - **Any app, nothing to set up in the app.** It looks at the screen and taps like you do. On the Mac it also uses

## 星数曲线

```mermaid
xychart-beta
    title "kuafuai/andee 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 2381 --> 6542
    line [3202, 3254, 3308, 3342, 3346, 3382, 2727, 3874, 4395, 4780, 5188, 6106, 6132, 6144, 6148, 6151, 6157, 6153, 6163, 6173, 6180, 6186, 6196, 5437, 5619, 5627, 5630]
```

2026-10-28 3,202 → 2026-11-30 5,630（+2,428）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `91fa110f5068` · [字段定义](../../DATASET.md)*
