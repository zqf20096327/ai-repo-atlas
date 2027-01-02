# esrrhs/divvy

⭐ 62 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/esrrhs/divvy) · 个人维护 · 中文 README

**操控多个桌面 Coding Agent 应用的单 exe 代理层**

一个单可执行文件的代理层工具：用户只与 divvy 对话，底层由 Qoder、WorkBuddy、Trae、DuMate、MiniMax Code、豆包等桌面 Agent 应用执行任务。divvy 通过 Windows UI Automation 或 CDP 直接操作这些应用的窗口（输入请求、读取输出），不调用其 API、不内置模型。提供额度用尽后的执行者自动切换与会话迁移、/goal 自动验收循环、一键签到、目录侧栏与可追溯日志。桌面窗口与 GUI 对话驱动目前仅 Windows 10/11 可用；macOS/Linux 需用 -web 或 -no-open 模式。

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

- 额度用尽后按备选链（workbuddy→trae→dumate→minimax→qoder→doubao）自动切换执行者并迁移会话
- /goal 自动验收：每轮结束后按固定格式验收，未通过带原因继续
- 通过 UI Automation 或 CDP 操作应用窗口，不调用应用 API、不需要其 token
- 单 exe、内置 WebView2 桌面窗口，不依赖 Node 与外部浏览器

## 适用场景

- 在统一的对话界面里使用多个桌面 Coding Agent，不用逐个打开应用
- 某个 Agent 应用额度用完时，把当前对话无缝迁移到下一个继续
- 对目标任务运行多轮自动验收循环直到通过

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Agent 的上层操控者，单 exe 的代理层。** 你只跟 divvy 对话；底层由 Qoder、WorkBuddy、Trae、DuMate、MiniMax Code 等桌面 Agent 应用在自己的窗口里干活。divvy 直
> L17: - **纯代理**：没有内置模型、没有任务树、没有工具循环。真正改代码的是外部 Agent 应用。
> L19: - **直接操作应用**：Windows UI Automation / macOS 辅助功能 API 找窗口/输入框/发送按钮；不调用应用 API，不需要它的 token。

## 星数曲线

```mermaid
xychart-beta
    title "esrrhs/divvy 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-12-04 62 → 2027-01-02 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3e9a48c83587` · [字段定义](../../DATASET.md)*
