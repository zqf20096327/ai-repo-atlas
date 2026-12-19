# bytesbay/pi-gpui

⭐ 284 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**为 pi 编码 agent 提供原生桌面 GUI（Rust+GPUI）**

用 Rust 与 GPUI（Zed 的 UI 框架）编写的 pi 编码 agent 图形客户端，通过 RPC 运行用户已安装的 pi，复用其模型、扩展、技能与会话。功能覆盖多项目多会话侧栏、slash 命令、会话树与分支、跨会话搜索、文件/图片粘贴、插件实时视图、按会话切换模型与思考级别、pi setups 多账户目录、上下文用量环等。应用约 16 MB、自更新；依赖系统已装 pi 1.4+，Intel 版与 Linux/Windows 版为 beta。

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

- 经 RPC 复用已有 pi：同模型、扩展、技能与会话，终端会话可用 /gpui 迁入
- 多项目多会话并行，每会话独立运行一个 pi 进程
- 任意语言插件：可绘制工具调用内实时视图（内置 DOOM 示例）
- pi setups：每个项目可绑定独立 pi 可执行文件与 agent 目录

## 适用场景

- 在桌面上管理多个项目的 pi 编码 agent 会话
- 用图形界面查看会话树、回溯或从任意消息分叉
- 为不同 Claude 订阅配置独立的 pi agent 目录
- 用插件在工具调用内嵌自定义实时视图

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 167 --> 293
    line [177, 184, 189, 194, 197, 204, 205, 209, 211, 212, 215, 220, 223, 227, 229, 232, 234, 237, 244, 248, 251, 254, 262, 268, 282, 283]
```

2026-11-20 177 → 2026-12-19 283（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `13fd64db862a` · [字段定义](../../DATASET.md)*
