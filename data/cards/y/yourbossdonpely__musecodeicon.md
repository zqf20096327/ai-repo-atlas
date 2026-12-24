# yourbossdonpely/musecodeicon

⭐ 4 · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/yourbossdonpely/musecodeicon) · [官网](https://github.com/yourbossdonpely/musecodeicon/releases/latest) · 个人维护

**为 Muse Code CLI 提供桌面 GUI 的非官方客户端**

基于 Tauri 2 的桌面应用（另有旧版 Windows 桥接 GUI），通过官方 `muse` CLI 驱动 Meta Muse Code，以窗口形式呈现 agentic 编码线程、审批、内联 diff、文件查看器、计划/用量表与命令面板。功能含定时提示、按提示自动加载技能、MCP 管理器、回滚、worktree、handoff 等。应用自身不存储凭据，读取用户已完成的 `muse login`；需自备付费订阅与官方 CLI。Windows/macOS/Linux 提供安装包，构建需 Node.js 22+ 与 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面窗口内呈现线程、审批、内联 diff 与文件查看器
- 定时提示、技能自动加载、MCP 管理器等 30+ 项功能
- 读取 muse login，应用自身不存储凭据
- 三平台安装包，支持自更新

## 适用场景

- 在图形窗口中管理 Muse Code 的编码会话与审批
- 为多个项目分别维护线程与工作流
- 查看各线程的计划用量与成本估算

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: MuseCodeIcon drives **Meta Muse Code** (your paid subscription) through the official `muse` CLI in a real window: t
> L33: |**MuseCodeIcon**|`muse-cli-gui-desktop/`|A standalone **desktop app** (Tauri 2: Windows, macOS, Linux) for the `mu

## 星数曲线

```mermaid
xychart-beta
    title "yourbossdonpely/musecodeicon 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8d7a3ffb030d` · [字段定义](../../DATASET.md)*
