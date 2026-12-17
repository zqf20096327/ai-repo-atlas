# bytesbay/pi-gpui

⭐ 268 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**pi 编码 agent 的原生 Rust 桌面图形界面客户端**

为 pi coding agent 提供原生 GUI 的桌面客户端，以 Rust 与 GPUI（Zed 的 UI 框架）编写，不使用 Electron 或 webview。应用通过 RPC 运行用户已安装的 pi，共用同一批模型、扩展、技能与会话。功能覆盖多项目/多会话并行、会话树与分支、全库会话搜索、斜杠命令、文件/图片粘贴、任意语言插件（可在工具调用中绘制实时视图）、多模型 provider 登录、多套 pi setups 等。macOS 走 brew 或签名包，Linux 用安装脚本，Windows 解压 zip，应用内置自更新。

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

- 通过 RPC 运行已有的 pi，共用同一批模型、扩展、技能与会话
- 会话树导航、分支 fork/回退与跨项目全文搜索（含正则）
- 任意语言插件系统，支持在工具调用内绘制实时视图
- 多 pi setups：按项目指定不同 pi 可执行文件与 agent 文件夹

## 适用场景

- 在图形界面管理多个项目的 pi 编码会话
- 把终端里已开始的 pi 会话迁移到桌面继续
- 同一台机器切换多个 Claude 订阅账号（每个 setup 独立 agent 目录）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 165 --> 277
    line [174, 175, 177, 184, 189, 194, 197, 204, 205, 209, 211, 212, 215, 220, 223, 227, 229, 232, 234, 237, 244, 248, 251, 254, 262, 268]
```

2026-11-18 174 → 2026-12-17 268（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6b36dc8a8fba` · [字段定义](../../DATASET.md)*
