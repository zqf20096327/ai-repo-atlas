# mistqkw/cl0udly-mobile

⭐ 169 · Kotlin · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/mistqkw/cl0udly-mobile) · [官网](https://almost-apps.vercel.app/en/download/cl0udly) · 个人维护

**在 Android 手机上运行完整 OpenCode 服务器的客户端**

cl0udly 是一款非官方的 Android 客户端，通过 proot（免 root）在手机内解包 Ubuntu 24.04 并启动 `opencode serve`，为触屏提供聊天界面。Agent 可写并运行代码、生成图表与 SVG 图片、构建实时预览页面，并通过 MCP 服务器操作手机工具（通知、相机、剪贴板等）。支持多 agent 并行、SKILL.md 技能导入、GitHub 设备码登录。OpenCode 固定在 1.19.4 版本；因 Android 29+ 限制，以 APK 分发而非 Google Play。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- proot 内运行完整 OpenCode 服务器，Android 8+ 免 root
- 回复内绘制折线/柱状/饼图、数学图与 SVG
- OpenCode subagent 并行的多 agent 团队
- 经 MCP 服务器提供通知、相机、位置等手机工具

## 适用场景

- 只带手机时让 agent 写代码并直接预览网页
- 导入已有的 Claude/ChatGPT SKILL.md 技能
- 通过 GitHub 让 agent 代为 clone、commit、push

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: cl0udly runs a full OpenCode server on your Android phone. It unpacks Ubuntu 24.04 in proot (no root), starts `open
> L68: **Any model.** OpenCode Zen and Go, the free models, GitHub Copilot, a key for any provider OpenCode supports, or y
> L91: OpenCode is pinned to 1.19.4 (`RuntimeController.OC_VERSION`), the version the app is tested against.

## 星数曲线

```mermaid
xychart-beta
    title "mistqkw/cl0udly-mobile 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 24 --> 173
    line [36, 37, 38, 39, 40, 44, 47, 48, 84, 102, 110, 123, 131, 133, 136, 140, 143, 146, 150, 152, 153, 159, 161, 161]
```

2026-11-25 36 → 2026-12-24 161（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0b272a74bfcd` · [字段定义](../../DATASET.md)*
