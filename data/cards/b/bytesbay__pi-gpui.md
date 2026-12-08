# bytesbay/pi-gpui

⭐ 234 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护

**pi 编码代理的原生桌面 GUI（Rust/GPUI）**

用 Rust 与 Zed 的 UI 框架 GPUI 编写的 pi 编码代理原生图形客户端，无 Electron/webview。通过 RPC 驱动用户已安装的 pi，沿用终端中的模型、扩展、技能与会话。提供多项目会话侧栏、会话树与分支、全库正则搜索、任意语言插件（可在工具调用内绘制实时视图）、模型登录与按会话的模型/思考级别设置。支持 macOS 13+（Apple silicon 与 Intel）与 Linux（beta，x86_64/arm64），需 pi 1.4+，不支持 Windows。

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

- 通过 RPC 运行已有 pi，共享终端侧的模型、扩展、技能与会话
- 多项目并行会话，每个会话独立运行 pi，切换不中断
- 插件可用任意语言编写，支持在工具调用内绘制实时视图
- 应用自更新，发布版经 Developer ID 签名与公证

## 适用场景

- 在图形界面中管理 pi 编码代理的多项目会话
- 把终端里已开始的 pi 会话通过 /gpui 命令迁移到 GUI 继续
- 跨会话按正则搜索历史消息与回答

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L39: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal
> L68: - Log pi in to model providers from the app: Settings → Model providers, or `/login` in a chat. pi's own `pi auth l

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 254
    line [6, 24, 62, 109, 128, 159, 165, 168, 174, 175, 177, 184, 189, 194, 197, 204, 205, 209, 211, 212, 215, 220, 223, 227, 229, 232, 232]
```

2026-11-08 6 → 2026-12-08 232（+226）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9176d9c4a20d` · [字段定义](../../DATASET.md)*
