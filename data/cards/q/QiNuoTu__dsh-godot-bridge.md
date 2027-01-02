# QiNuoTu/dsh-godot-bridge

⭐ 9 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/QiNuoTu/dsh-godot-bridge) · [官网](https://github.com/QiNuoTu/dsh-godot-bridge#readme) · 个人维护 · 中文 README

**DSH 插件：让 AI 通过 TCP 操作 Godot 引擎做全栈游戏开发**

基于 Smalldy/godot-bridge 修复的 DSH 插件，面向使用 DeepSeek Harness 的开发者：AI agent 通过游戏内 TCP 交互服务器运行 Godot 工程，提供 12 个 godot_* 工具覆盖场景检视与搭建、输入注入、截图落盘、脚本校验、无头批处理、工程文件生成与导出，共约 108 条游戏内命令。命令走插件进程内长连接（实测单条 26–29 ms）；工具按需加载，仅对加载过技能的 agent 可见；要求 DSH ≥0.3.0 与 Godot 4.x，经 npm 或 GitHub 源码安装。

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

- 12 个 godot_* 工具覆盖从创建工程到导出发布的完整流程
- 游戏内 TCP 交互服务器携带约 108 条命令（场景树、输入、物理、音频、网络等）
- 进程内长连接：普通命令 26–29 ms，截图 73–94 ms
- skill 按需加载 + 工具门禁，未加载技能的会话不付出 token

## 适用场景

- 不打开 Godot 编辑器，由 AI 全程驱动搭建与调试游戏场景
- AI 写完脚本后截图复核画面再确认修改效果
- 无头批量跑命令做回归验证与脚本静态校验
- 生成 Godot 工程文件、autoload、输入映射与导出预设

## 场景标签

`编码 Agent` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: DSH 插件：**Godot 4.x 全栈游戏开发**。让 AI 通过 TCP 交互服务器操作引擎：场景检视、场景搭建、输入注入、截图查看、项目文件编辑与导出。
> L29: |DSH|**≥ 0.3.0（含 rc），< 0.4.0**|
> L69: |引擎与实例|`godot_set_engine_path` · `godot_ping` · `godot_run_project` · `godot_stop_project` · `godot_get_debug_outpu

## 星数曲线

```mermaid
xychart-beta
    title "QiNuoTu/dsh-godot-bridge 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 10
    line [3, 5, 6, 8, 9, 9]
```

2026-12-18 3 → 2027-01-02 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c19cff66f0f5` · [字段定义](../../DATASET.md)*
