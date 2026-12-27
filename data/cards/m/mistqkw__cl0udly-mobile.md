# mistqkw/cl0udly-mobile

⭐ 171 · Kotlin · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/mistqkw/cl0udly-mobile) · [官网](https://almost-apps.vercel.app/en/download/cl0udly) · 个人维护

**在 Android 手机上运行完整 OpenCode 服务器的客户端**

通过 proot（免 root）在手机上解包 Ubuntu 24.04 并运行 `opencode serve`，为触屏设计的客户端提供聊天、图表与图片渲染、artifacts 预览、多子代理并行（agent teams）、SKILL.md 技能导入与生成、GitHub 设备码登录与推送/PR、手机工具 MCP 服务器（通知/相机/剪贴板等）。Opencode 固定在 1.19.4。提供 Android APK、armv7 仅客户端版及 Windows/macOS/Linux 桌面版；构建需 JDK 21。非官方客户端，beta 阶段。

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

- proot 免 root 运行完整 OpenCode 服务器于手机
- 回复内渲染折线/柱状/饼图、数学绘图与 SVG
- 多子代理并行与每步命令/diff 审查及文件回滚
- 手机工具经 MCP 服务器供 agent 调用，可逐项关闭

## 适用场景

- 在无电脑时让 agent 写代码并即时预览生成的网页
- 扫描 QR 码连接电脑上的 OpenCode 并同步会话
- 通过 GitHub 让 agent 克隆、提交、推送并开 PR

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: cl0udly runs a full OpenCode server on your Android phone. It unpacks Ubuntu 24.04 in proot (no root), starts `open
> L68: **Any model.** OpenCode Zen and Go, the free models, GitHub Copilot, a key for any provider OpenCode supports, or y
> L84: - `runtime/` downloads and unpacks the rootfs and OpenCode and runs them through proot (from Termux, shipped as `li

## 星数曲线

```mermaid
xychart-beta
    title "mistqkw/cl0udly-mobile 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 25 --> 184
    line [38, 39, 40, 44, 47, 48, 84, 102, 110, 123, 131, 133, 136, 140, 143, 146, 150, 152, 153, 159, 161, 169, 170, 171]
```

2026-11-28 38 → 2026-12-27 171（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6a8f09a6b2bd` · [字段定义](../../DATASET.md)*
