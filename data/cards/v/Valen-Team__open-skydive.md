# Valen-Team/open-skydive

⭐ 893 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**开源跨平台桌面 AI 助手，语音/文本操控并审批桌面操作**

以 Electron 构建的桌面代理应用：通过 Spotlight 式输入条用语音或文本驱动鼠标、键盘与浏览器操作，内置离线中英文语音识别与本地 OCR，提供 Auto-run / Confirm Each Step / Guide Only 三级权限及支付、删除等操作的硬性确认门槛，Esc 随时中断。模型接入支持 11 个 API/本地服务商及 Codex CLI、Claude Code 等免密钥登录。提供 macOS/Windows/Linux 安装包与脚本安装、Homebrew、源码运行（Node.js 22.12+）。零遥测声明，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 134MB 离线中英文语音识别包，本地音频不上传
- 三级权限（Auto-run/逐步确认/仅指导）与敏感操作强制审批
- 11 个 API/本地服务商接入加 4 种 CLI 账号免密钥登录
- 本地视觉与 OCR 的独立 MCP stdio 服务器，供 Claude Code/Codex/Cursor/OpenCode 调用

## 适用场景

- 跨窗口比较报价、填写表单并保存草稿
- 语音打开应用与网页并完成导航筛选
- 仅指导模式下学习界面操作而不代替点击
- 保存可复用的 / 工作流一键重放任务

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3:  The interruptible open-source AI desktop assistant · macOS, Windows &amp; Linux
> L35: - **100% on-device speech & instant local actions.** Native installers bundle a `134 MB` Apache-2.0 Mandarin/Englis
> L36: - **Inline 3-tier permissions with a hard safety floor.** Switch anytime on the bar between **Auto-run** (default),

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/open-skydive 星数(近 14 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 973
    line [91, 273, 370, 418, 468, 557, 613, 670, 706, 737, 778, 803, 875, 893]
```

2026-12-17 91 → 2026-12-31 893（+802）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a712adfdb0fe` · [字段定义](../../DATASET.md)*
