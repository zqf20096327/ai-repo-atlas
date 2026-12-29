# mistqkw/cl0udly-mobile

⭐ 175 · Kotlin · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/mistqkw/cl0udly-mobile) · [官网](https://almost.ink/en/download/cl0udly) · 个人维护

**在 Android 手机上运行完整 OpenCode 服务器的客户端**

在 Android 手机（8+，arm64）上通过 proot（免 root）解包 Ubuntu 24.04，运行 `opencode serve`，并提供触屏适配的 Compose 客户端界面。代理可编写并运行代码、构建即时预览的站点、在回复中绘制折线/柱状/饼图与 SVG 图，并可调用手机工具（通知、相机、剪贴板等，经 MCP 服务器）。支持 OpenCode 子代理并行工作、SKILL.md 技能导入、GitHub 设备码登录后 clone/commit/push/PR。OpenCode 版本固定为 1.19.4；armv7 版本仅作客户端连接电脑，不含本地服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- proot 免 root 在手机上运行完整 OpenCode 服务器（固定 1.19.4）
- 回复内绘制图表与 SVG，Artifacts 即时预览网页
- 多代理团队并行 + SKILL.md 技能导入（兼容 Claude/ChatGPT 技能）
- 通过 MCP 服务器提供通知/相机/剪贴板等手机工具

## 适用场景

- 只用手机运行 AI 编码代理，无需电脑
- 让代理直接生成图表、页面等可即时查看的内容
- 通过 GitHub 让代理代为提交代码和开 PR
- 扫码连接电脑上的 OpenCode，手机与电脑共享会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: cl0udly runs a full OpenCode server on your Android phone. It unpacks Ubuntu 24.04 in proot (no root), starts `open
> L68: **Any model.** OpenCode Zen and Go, the free models, GitHub Copilot, a key for any provider OpenCode supports, or y

## 星数曲线

```mermaid
xychart-beta
    title "mistqkw/cl0udly-mobile 星数(近 24 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 27 --> 188
    line [40, 44, 47, 48, 84, 102, 110, 123, 131, 133, 136, 140, 143, 146, 150, 152, 153, 159, 161, 169, 170, 171, 175, 175]
```

2026-11-30 40 → 2026-12-29 175（+135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `402f90f74239` · [字段定义](../../DATASET.md)*
