# myYangyunfan/dsh_desktop

⭐ 776 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/myYangyunfan/dsh_desktop) · [官网](https://github.com/myYangyunfan/dsh_desktop/releases) · 个人维护 · 中文 README

**DSH 插件整合桌面客户端：Windows 等平台双击即用**

将 dsh CLI 与 33 个精选插件打包为开箱即用的桌面客户端，基于 Tauri 2（Rust）外壳加内置 Node 运行时，目标机器无需预装 Node.js。提供 Windows 安装版/便携版、macOS dmg 与 Linux AppImage/deb，内置插件商店、Bot 团队群聊、文件工作台、桌面通知、余额显示，以及坏插件自动修复、内核崩溃重启的守护链。Lite 便携版不含内置 Node，需本机 Node ≥ 22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 随包交付 33 个经兼容验证的插件，含来源与许可记录
- 内置独立 Node 运行时，安装即用无需环境配置
- boot 守护链：坏插件自动修复、坏配置重建、崩溃原地重启
- 客户端双源更新（GitHub/Gitee）带 sha256 fail-closed 校验

## 适用场景

- 在 Windows 上双击启动 dsh agent 会话而不手动装 Node 和插件
- 把 Bot 团队和群聊当成长期协作工作台使用
- 用文件工作台查看会话中的代码改动与 Diff
- 通过远程访问插件从手机操控桌面 DSH

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **把 DSH 里最好用的一批插件，做成一个开箱即用的桌面客户端。**
> L39: - **完整 dsh，离线可用** — 打包官方 `@deepseek-ai/dsh` 与官方插件全集，断网也能启动。
> L226: **v0.5.0 起为 Tauri 2（Rust）架构**——Electron 壳已退休，其全部职责（窗口 / IPC / 更新 / 打包）由 Rust 侧逐 crate 复刻，契约先行（`dsh-tauri/contracts

## 星数曲线

```mermaid
xychart-beta
    title "myYangyunfan/dsh_desktop 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 753 --> 778
    line [758, 756, 755, 758, 761, 765, 768, 769, 770, 774, 773, 772, 774, 776, 773, 774, 773, 773]
```

2026-11-20 758 → 2026-12-19 773（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1cf0794458ae` · [字段定义](../../DATASET.md)*
