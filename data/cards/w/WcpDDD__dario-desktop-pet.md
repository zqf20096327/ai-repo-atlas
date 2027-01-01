# WcpDDD/dario-desktop-pet

⭐ 4 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/WcpDDD/dario-desktop-pet) · 个人维护 · 中文 README

**macOS/Windows Live2D 桌宠：可视化监听本机 AI Coding Agent 任务并秒切会话**

基于 Tauri v2 + Live2D + Rust 的桌面宠物应用，通过各 Agent 的 hooks 配置监听 Antigravity、Cursor、Codex、Claude Code、Gemini CLI、Windsurf、OpenCode 等 9 种 AI Coding Agent 的任务开始/完成事件，以胶囊进出、并发阈值演出等动效呈现多任务状态，并提供全局快捷键精准切回对应会话/标签页/窗格。内置 Rust 上报 CLI（冷启动 <5ms、离线静默降级）、皮肤与 Agent 插件扩展机制、太鼓达人摸鱼小游戏。提供 Windows NSIS/MSI 与 macOS dmg 安装包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 插件化接入 9 种主流 AI Coding Agent，读取其 hooks 配置上报任务事件
- 全局快捷键（⌘⇧J / Ctrl+Shift+J）精准切回对应 Agent 会话/标签页/窗格
- 热加载皮肤插件（skin.json + UV 贴图）与自定义 Agent JSON 清单扩展
- 原生 Rust 上报 CLI dario-hook，冷启动 <5ms，离线静默降级 exit 0

## 适用场景

- 同时跑多个 AI Coding Agent 任务时统一监控进度
- 任务完成后一键切回对应会话，减少窗口切换操作
- 为桌宠添加自定义 Live2D 皮肤或接入自定义 Agent

## 场景标签

 · 领域:开发工具/桌面应用

## 证据(README 行号)

> L3: > 一款基于 **Tauri v2 + Live2D + Rust** 的 **macOS & Windows** AI Agent 桌面宠物：统一监听本机所有主流 AI Coding Agent 的任务开始与完成，用“吞进西瓜肚 
> L29: ### 3. 插件化接入 9 大主流 Agent + 自定义扩展
> L22: - **🥁 达里奥太鼓达人摸鱼模式（v0.5.0 新增）**：点脚下 **`🥁 太鼓`** 或托盘菜单随时开启！支持 **`F/J`（咚·敲屁股）/`D/K`（咔·敲鼓边）** 四键音游手感与**纯鼠标敲屁股/右键敲边**防社死伪

## 星数曲线

```mermaid
xychart-beta
    title "WcpDDD/dario-desktop-pet 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ed5fbb53bdaf` · [字段定义](../../DATASET.md)*
