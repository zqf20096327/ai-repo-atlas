# bytesbay/pi-gpui

⭐ 248 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护

**为 pi 编码 agent 提供原生桌面 GUI 客户端**

用 Rust 与 GPUI（Zed 的 UI 框架）编写的 pi coding agent 桌面客户端，通过 RPC 运行用户已有的 pi，复用其模型、扩展、技能与会话。功能包括多项目多会话侧栏、slash 命令、会话树与分支、跨会话全文检索、文件/图片粘贴、插件系统（可在工具调用内渲染实时视图）、按会话切换模型与思考等级、上下文用量环形指示与 token 统计。依赖本机已安装的 pi 1.4+。Windows 与 Linux x86_64/Intel 构建标注为 beta。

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

- 通过 RPC 运行已有 pi，共享模型、扩展、技能与会话
- 会话树、分支 fork/回退与跨项目全文检索（支持正则）
- 任意语言编写的插件系统，可在工具调用内绘制实时视图
- 应用体积 16 MB，空闲内存约 75 MB，支持应用内自更新

## 适用场景

- 在桌面 GUI 中管理多个项目的 pi 编码会话
- 把终端里开始的 pi 会话迁移到图形界面继续
- 跨项目搜索历史会话中的消息与回答

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L44: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 25 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 151 --> 256
    line [159, 165, 168, 174, 175, 177, 184, 189, 194, 197, 204, 205, 209, 211, 212, 215, 220, 223, 227, 229, 232, 234, 237, 244, 248]
```

2026-11-14 159 → 2026-12-13 248（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `0f92f0e317f3` · [字段定义](../../DATASET.md)*
