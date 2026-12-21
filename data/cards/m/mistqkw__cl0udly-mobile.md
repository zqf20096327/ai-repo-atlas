# mistqkw/cl0udly-mobile

⭐ 153 · Kotlin · MIT · 推送 2026-12-16 · [GitHub](https://github.com/mistqkw/cl0udly-mobile) · [官网](https://almost-apps.vercel.app/en/download/cl0udly) · 个人维护

**在 Android 手机上运行完整 OpenCode 服务器的客户端应用**

在 Android 8+ 设备上通过 proot（免 root）解包 Ubuntu 24.04 并运行 `opencode serve`，为触屏提供聊天界面：支持图表与图片内嵌回复、artifacts 管理、多 agent 并行协作、SKILL.md 技能导入与生成、GitHub 设备码登录后的克隆/提交/推送/PR 操作，以及通过 MCP 服务器调用手机工具（通知、剪贴板、相机等）。提供 arm64/armv7 APK 及 Windows/macOS/Linux 桌面版；armv7 版仅作客户端连接电脑端 OpenCode。OpenCode 版本固定为 1.19.4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- proot 免 root 在手机上运行完整 OpenCode 服务器（Ubuntu 24.04）
- 回复内嵌图表、SVG 与实时预览 artifacts
- OpenCode subagents 并行协作，每个可配置名称/角色/模型
- 通过 MCP 服务器调用手机工具（通知、相机、剪贴板等，可逐项关闭）

## 适用场景

- 在无电脑的情况下让 AI agent 在手机上写代码并即时预览页面
- 让 agent 操作手机功能（提醒、剪贴板、拍照等）完成任务
- 扫码连接电脑端 OpenCode，在手机与电脑间同步聊天与记忆

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: cl0udly runs a full OpenCode server on your Android phone. It unpacks Ubuntu 24.04 in proot (no root), starts `open
> L68: **Any model.** OpenCode Zen and Go, the free models, GitHub Copilot, a key for any provider OpenCode supports, or y
> L85: - `api/` is a REST and SSE client for OpenCode 1.x.

## 星数曲线

```mermaid
xychart-beta
    title "mistqkw/cl0udly-mobile 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 24 --> 164
    line [35, 36, 37, 38, 39, 40, 44, 47, 48, 84, 102, 110, 123, 131, 133, 136, 140, 143, 146, 150, 152, 153, 153]
```

2026-11-22 35 → 2026-12-21 153（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0b406949c207` · [字段定义](../../DATASET.md)*
