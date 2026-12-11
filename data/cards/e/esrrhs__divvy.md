# esrrhs/divvy

⭐ 62 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/esrrhs/divvy) · 个人维护 · 中文 README

**操控桌面 AI Agent 应用窗口的统一代理层，单 exe**

divvy 是一个单可执行文件的代理层：用户只与 divvy 对话，它通过 Windows UI Automation 或 CDP 直接操作 Qoder、WorkBuddy、Trae、DuMate、MiniMax Code 等桌面 Agent 应用的窗口——写入请求、读取回复，不调用这些应用的 API。提供 auto 执行者按备选链自动挑选与额度用尽切换、长会话带摘要交接、/goal 自动验收循环、目录分组的会话管理。无内置模型与任务树，改代码由外部 Agent 应用完成。桌面窗口仅 Windows 10/11，其他平台可用 -web 模式。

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

- 通过 UI Automation/CDP 操作外部 Agent 应用窗口，不调用其 API、不需其 token
- auto 执行者按 workbuddy→trae→dumate→minimax→qoder 备选链自动切换与额度迁移
- /goal 自动验收循环：每轮按固定格式验收，未通过带原因继续
- 单 exe 内置 WebView2 桌面窗口，不依赖 Node 或外部浏览器

## 适用场景

- 在多个桌面 AI 编码 Agent 之间无缝切换而不断对话
- 某个 Agent 应用额度用完后自动迁移到下一个继续任务
- 对 Agent 执行结果做自动验收循环直到目标达成

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: - **纯代理**：没有内置模型、没有任务树、没有工具循环。真正改代码的是外部 Agent 应用。
> L18: - **统一虚拟接口**：上层会话/UI 只依赖 `pkg/agent` 的 Supervisor/Executor，具体 WorkBuddy/Qoder/CDP/GUI 适配器在 `pkg/backends` 内；架构测试禁止 
> L19: - **直接操作应用**：Windows UI Automation 找窗口/输入框/发送按钮；不调用应用 API，不需要它的 token。

## 星数曲线

```mermaid
xychart-beta
    title "esrrhs/divvy 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-11-12 62 → 2026-12-11 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f6790803580a` · [字段定义](../../DATASET.md)*
