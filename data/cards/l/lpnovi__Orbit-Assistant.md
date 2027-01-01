# lpnovi/Orbit-Assistant

⭐ 18 · Java · MPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lpnovi/Orbit-Assistant) · 个人维护

**开源 Android AI 助手：侧键悬浮调用、屏幕上下文与设备操作**

面向 Android 10+ 的开源 AI 助手应用，通过系统数字助手手势或侧键在任意应用上方弹出悬浮层，可按用户选择附加当前屏幕文本或截图，并执行定时器、提醒、日历、媒体、手电筒等设备操作。支持全量聊天、PDF 阅读问答、Routines 自动化与主题定制。模型可自选：ChatGPT 账号登录、本地离线组件 Orbit Local、或以自有 API key 接入其他服务商。以 GitHub Releases APK 分发，非 Google Play 渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 悬浮层覆盖当前应用，屏幕上下文仅在用户点击时附加
- 设备操作走 Android 权限体系，关键变更需确认
- Routines 自动化支持条件分支、时间/位置触发与声明式 Extensions
- 可选 Orbit Local 组件提供设备端离线生成

## 适用场景

- 读文章时悬浮调出助手总结当前页面
- 用语音或文字创建提醒、日历事件和定时器
- 在支持的设备上本地离线对话以保护隐私

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Orbit brings system assistant access, screen context, safe device actions, automation, and a full conversation app i
> L54: |**Choose how Orbit thinks**|Pick the provider, model and reasoning strength yourself, per chat; Orbit always uses 

## 星数曲线

```mermaid
xychart-beta
    title "lpnovi/Orbit-Assistant 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-03 15 → 2027-01-01 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ba2899680e15` · [字段定义](../../DATASET.md)*
