# esrrhs/divvy

⭐ 62 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/esrrhs/divvy) · 个人维护 · 中文 README

**统一操控多个桌面编程 Agent 应用的单文件代理层**

Go 编写的单可执行文件，用户与其对话，由它通过 Windows UI Automation / macOS 辅助功能 API 或 CDP 直接操作 Qoder、WorkBuddy、Trae 等外部 Agent 应用的窗口完成编码任务。自身不内置模型与工具循环，上层会话为事实源；支持按备选链切换执行者、额度用尽时带摘要迁移会话、/goal 自动验收循环与一键签到。桌面 GUI 与对话驱动目前仅 Windows 10/11，macOS/Linux 需用 -web 或 -no-open 模式。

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

- 单 exe，内置 WebView2 桌面窗口，不依赖 Node 或外部浏览器
- 通过窗口操作外部 Agent 应用，不调用其 API、不需要其 token
- 额度用尽自动按备选链切换执行者并重交对话摘要
- 长会话迁移：最近 6 轮保留、更早在 32KB 预算内压缩并写 handoffs 文件

## 适用场景

- 多个桌面 Agent 应用额度分散时统一会话、自动切换执行者
- 用 /goal 让 Agent 循环验收编码目标直到通过
- 在 Windows 上以单一入口管理多个已登录的编程 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Agent 的上层操控者，单 exe 的代理层。** 你只跟 divvy 对话；底层由 Qoder、WorkBuddy、Trae、DuMate、MiniMax Code 等桌面 Agent 应用在自己的窗口里干活。divvy 直
> L17: - **纯代理**：没有内置模型、没有任务树、没有工具循环。真正改代码的是外部 Agent 应用。
> L19: - **直接操作应用**：Windows UI Automation / macOS 辅助功能 API 找窗口/输入框/发送按钮；不调用应用 API，不需要它的 token。

## 星数曲线

```mermaid
xychart-beta
    title "esrrhs/divvy 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-11-25 62 → 2026-12-24 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `54f47f737ddb` · [字段定义](../../DATASET.md)*
