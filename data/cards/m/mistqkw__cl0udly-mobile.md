# mistqkw/cl0udly-mobile

⭐ 193 · Kotlin · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/mistqkw/cl0udly-mobile) · [官网](https://almost.ink/en/) · 个人维护

**在 Android 手机上运行完整 OpenCode 服务器的客户端应用**

在 Android 8+ 手机上通过 proot（免 root）解包 Ubuntu 24.04 并运行 OpenCode 服务器，配触屏定制的应用界面；agent 可写代码、即时预览所建网站、在回复中绘制图表与图片，并可通过 Shizuku 操作手机。arm64 版本自带服务器，armv7 版本仅连接电脑上的 OpenCode；也可扫码连接电脑端并同步会话。OpenCode 固定在 1.19.6，应用以 APK 分发（targetSdk 28），不通过 Google Play。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- proot 内运行完整 OpenCode 服务器，免 root，支持长时间任务续跑与锁屏审批
- 回复内直接渲染折线/柱状/饼图、数学绘图与 SVG 图片
- 多 agent 协作（命名角色与模型）及 SKILL.md 技能导入
- GitHub 设备码登录后可 clone/commit/push/开 PR，内置手机工具 MCP 服务器

## 适用场景

- 在没有电脑的情况下用手机让 agent 写代码并运行
- 让 agent 读写手机上的文件、发通知和提醒
- 扫码连接电脑上的 OpenCode，在手机与电脑间同步对话

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L16: cl0udly runs a full OpenCode server on your Android phone. It unpacks Ubuntu 24.04 in proot (no root), starts `open
> L85: - `api/` is a REST and SSE client for OpenCode 1.x.
> L91: OpenCode is pinned to 1.19.6 (`RuntimeController.OC_VERSION`), the version the app is tested against.

## 星数曲线

```mermaid
xychart-beta
    title "mistqkw/cl0udly-mobile 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 205
    line [44, 47, 48, 84, 102, 110, 123, 131, 133, 136, 140, 143, 146, 150, 152, 153, 159, 161, 169, 170, 171, 175, 187, 191, 191]
```

2026-12-03 44 → 2027-01-02 191（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0a7b52e6b1bf` · [字段定义](../../DATASET.md)*
