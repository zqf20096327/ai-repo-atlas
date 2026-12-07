# mistqkw/cl0udly-mobile

⭐ 102 · Kotlin · MIT · 推送 2026-12-06 · [GitHub](https://github.com/mistqkw/cl0udly-mobile) · [官网](https://almost-apps.vercel.app/en/download/cl0udly) · 个人维护

**在 Android 手机上运行完整 OpenCode 服务器的非官方客户端**

在 Android 手机（8+，需 arm64）上通过 proot 免 root 解包 Ubuntu 24.04 并启动 `opencode serve`，为触屏构建的 Compose 客户端。Agent 可写代码并运行、即时预览生成的站点、在回复中绘制折线/柱状/饼图与 SVG、以 subagent 并行协作、经 MCP 调用手机工具（通知/相机/剪贴板等），支持 GitHub 设备码登录进行 clone/commit/PR。OpenCode 固定为 1.19.4；armv7 版仅作连接电脑的客户端，不含本地服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 手机内 proot 运行 Ubuntu 24.04 + `opencode serve`，无需 root
- 回复内绘制图表/SVG，artifacts 即时预览与全屏运行
- 多 subagent 并行、SKILL.md 技能导入（兼容 Claude/ChatGPT 技能）
- 经 MCP 提供手机工具，支持 GitHub clone/commit/PR

## 适用场景

- 没有电脑时在手机上让 agent 写代码并运行项目
- 手机上即时预览 agent 搭建的网页和图表
- 用手机工具（提醒/相机/位置）扩展 agent 能力
- 扫码连接电脑上的 OpenCode，聊天与记忆同步

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L19: cl0udly runs a full OpenCode server on your Android phone. It unpacks Ubuntu 24.04 in proot (no root), starts `open
> L68: **Any model.** OpenCode Zen and Go, the free models, GitHub Copilot, a key for any provider OpenCode supports, or y

## 星数曲线

```mermaid
xychart-beta
    title "mistqkw/cl0udly-mobile 星数(近 15 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 22 --> 109
    line [29, 30, 33, 34, 35, 36, 37, 38, 39, 40, 44, 47, 48, 84, 102]
```

2026-11-15 29 → 2026-12-07 102（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0481ecfe3308` · [字段定义](../../DATASET.md)*
