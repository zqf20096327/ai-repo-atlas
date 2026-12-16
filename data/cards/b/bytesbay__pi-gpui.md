# bytesbay/pi-gpui

⭐ 262 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**为 pi 编码 agent 提供的 Rust/GPUI 原生桌面 GUI 客户端**

用 Rust 与 GPUI（Zed 的 UI 框架）编写的 pi 编码 agent 图形客户端，不含 Electron 与 webview，应用体积约 16 MB。通过 RPC 运行用户已有的 pi，沿用终端中的模型、扩展、技能与会话；提供多项目会话侧栏、会话树与分支、跨会话全文/正则搜索、拖放文件图片、插件实时视图、按会话的模型与思考级别、pi setups 多账户配置、上下文用量环与 tokens/s 显示。界面含简中等 5 种语言，支持自更新。运行前提是系统已装 pi 1.4+。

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

- 基于 Rust + GPUI，无 Electron/webview，约 16 MB、启动约 0.4s、空闲约 75MB 内存
- 通过 RPC 复用已有 pi 的模型、扩展、技能与会话，支持终端会话迁移（/gpui 命令与 pi-gpui:// 链接）
- 会话树/分支、跨项目会话搜索、插件实时视图（含运行 DOOM 的工具视图）
- pi setups：按项目绑定独立 agent 文件夹与 pi 可执行文件，可并存多个账户（如两个 Claude 订阅）

## 适用场景

- 用图形界面管理多个项目的 pi 编码 agent 会话
- 在 GUI 中切换、fork、搜索与导出 agent 对话
- 为不同项目/不同订阅账户配置独立的 pi 环境并从应用内登录模型服务商

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal
> L75: - Log pi in to model providers from the app: Settings → Model providers, or `/login` in a chat. pi's own `pi auth l

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 159 --> 271
    line [168, 174, 175, 177, 184, 189, 194, 197, 204, 205, 209, 211, 212, 215, 220, 223, 227, 229, 232, 234, 237, 244, 248, 251, 254, 262]
```

2026-11-17 168 → 2026-12-16 262（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `99ec0e652387` · [字段定义](../../DATASET.md)*
