# aliarabbasi5155/multimuse

⭐ 7 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/aliarabbasi5155/multimuse) · 个人维护

**多账号并排使用 Meta Muse AI 代理的桌面/移动客户端**

基于 Tauri 的非官方客户端，把多个 Muse（Meta 的 AI 代理）账号登录在同一窗口并排展示：每个账号使用独立的浏览器 profile（cookie 与存储隔离），支持单栏/分栏/网格布局、回复通知与未读徽标、账号命名配色区分、桌面端键盘快捷键，以及语音通话与下载转发。应用本身不含 AI 功能，仅加载 Muse 官方网页；本地存储数据、无服务器无分析。支持 macOS/Windows/Linux 安装包与 Android APK，iOS 需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每账号独立浏览器 profile，登录态互不混淆
- 并排/网格多窗格布局，可拖动分隔条调整，手机端可同屏两个
- 回复通知与未读徽标，可关闭预览文本
- 本地兼容性自检脚本，Muse 站点变更导致功能失效时提示

## 适用场景

- 同时登录工作与个人两个 Muse 账号，免去来回切换登录
- 在 Linux 上以 AppImage/deb/rpm 运行 Muse 网页端
- 在一个窗口网格里同时盯多个账号的回复通知

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  A light, friendly app for Muse, Meta's AI agent: every account signed in on its own,
> L32: - **Muse as you know it.** Each pane is Muse's own web app, so it looks and works like it does in your browser.

## 星数曲线

```mermaid
xychart-beta
    title "aliarabbasi5155/multimuse 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 7, 7]
```

2026-12-31 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `faed8ca54cf6` · [字段定义](../../DATASET.md)*
