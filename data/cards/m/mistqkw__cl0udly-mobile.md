# mistqkw/cl0udly-mobile

⭐ 170 · Kotlin · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/mistqkw/cl0udly-mobile) · [官网](https://almost-apps.vercel.app/en/download/cl0udly) · 个人维护

**在 Android 手机上运行完整 OpenCode 服务器的触屏客户端**

cl0udly 在 Android 8+ 设备上通过 proot（免 root）解包 Ubuntu 24.04，在手机内启动 `opencode serve` 并配以 Compose 构建的触屏应用；agent 可编写并运行代码、生成内联图表与 SVG、即时预览所建网站。支持多 agent 并行的子代理团队、SKILL.md 技能导入、GitHub 设备码登录（clone/commit/push/PR）、以及通知/相机/剪贴板等手机 MCP 工具。armv7 版本不带本地服务器，仅连接电脑上的 OpenCode；OpenCode 版本固定为 1.19.4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- proot 免 root 在手机内运行 OpenCode 服务器（Ubuntu 24.04 rootfs）
- 回复内联渲染折线/柱状/饼图、数学绘图与 SVG 图片
- 多子代理并行协作与 SKILL.md 技能（兼容 Claude/ChatGPT 技能导入）
- 通过 MCP 服务器向 agent 提供通知、相机、剪贴板、位置等手机工具

## 适用场景

- 只用手机编写并运行 agent 代码任务、即时预览生成的网站
- 给 agent 配置多个子代理分工完成长任务
- 在手机上通过 agent 操作 GitHub 仓库与 PR
- 让 agent 调用手机的通知、提醒、相机等能力

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19: cl0udly runs a full OpenCode server on your Android phone. It unpacks Ubuntu 24.04 in proot (no root), starts `open
> L68: **Any model.** OpenCode Zen and Go, the free models, GitHub Copilot, a key for any provider OpenCode supports, or y

## 星数曲线

```mermaid
xychart-beta
    title "mistqkw/cl0udly-mobile 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 25 --> 183
    line [38, 39, 40, 44, 47, 48, 84, 102, 110, 123, 131, 133, 136, 140, 143, 146, 150, 152, 153, 159, 161, 169, 170]
```

2026-11-27 38 → 2026-12-26 170（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `03e5a738997e` · [字段定义](../../DATASET.md)*
