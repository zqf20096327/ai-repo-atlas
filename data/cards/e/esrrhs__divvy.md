# esrrhs/divvy

⭐ 62 · Go · MIT · 推送 2026-12-01 · [GitHub](https://github.com/esrrhs/divvy) · 个人维护 · 中文 README

**统一操控多个桌面 Agent 应用的单 exe 代理层**

一个 Go 编写的单可执行文件，作为桌面 Agent 应用（Qoder、WorkBuddy、Trae、DuMate、MiniMax Code）的上层代理：用户只与 divvy 对话，divvy 通过 Windows UI Automation 或 CDP 操作各应用窗口完成输入/读取，不调用其 API。内置额度用尽后的执行者自动切换与带摘要的会话迁移、目录组织的会话管理、/goal 自动验收循环与可追溯日志。无内置模型与任务树，GUI 驱动目前仅 Windows 10/11，macOS/Linux 仅可 -web 启动 UI。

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

- 通过 UI Automation/CDP 直接操作外部 Agent 应用窗口，不代理其 API
- 额度用尽自动切换执行者，最近 6 轮完整保留并压缩更早轮次迁移会话
- /goal 自动验收循环（默认 30 轮，最多 200），不依赖底层应用内置功能
- 单 exe 内嵌 WebView2 桌面窗口，不依赖 Node 与外部浏览器

## 适用场景

- 在多个桌面编码 Agent 应用之间统一对话入口
- 某个 Agent 应用额度用完后无缝迁移到下一个继续同一任务
- 对编码任务设置目标并自动多轮验收

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Agent 的上层操控者，单 exe 的代理层。** 你只跟 divvy 对话；底层由 Qoder、WorkBuddy、Trae、DuMate、MiniMax Code 等桌面 Agent 应用在自己的窗口里干活。divvy 直
> L17: - **纯代理**：没有内置模型、没有任务树、没有工具循环。真正改代码的是外部 Agent 应用。
> L106: - GUI 驱动和桌面窗口目前仅 Windows 10/11；macOS/Linux 可用 `-web` 启动 UI，但 GUI 执行者会显示不可用。

## 星数曲线

```mermaid
xychart-beta
    title "esrrhs/divvy 星数(近 2 点)"
    x-axis ["2026-10-31", "2026-12-05"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-10-31 62 → 2026-12-05 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `97ba1c8200c2` · [字段定义](../../DATASET.md)*
