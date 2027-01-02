# PerryLink/dsh-click

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-click) · [官网](https://www.npmjs.com/package/dsh-click) · 个人维护 · 中文 README

**DeepSeek Harness 的 Windows 桌面控制插件：审批门禁的观察与操作**

面向 DeepSeek Harness 的社区插件，通过 Windows UI Automation 无障碍树与窗口截图提供 9 个桌面观察与操作工具（截图、读取控件树、点击、输入、滚动、按键、启动应用）。工作流遵循观察→校验→审批→执行→审计闭环：变更动作须引用带时效的 observationId，经像素/树漂移检查、进程身份双校验与用户审批后执行，并写入会话审计事件。仅支持 Windows，受 UIPI 限制无法操作管理员权限窗口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Windows UIA 无障碍树与截图的双通道观察
- basedOn 新鲜度门禁：动作须引用最近观察的 observationId，界面漂移即拒绝
- 进程身份双校验（PROCESS_CHANGED）与默认不抢前台（focusFallback: never）
- 所有写入动作默认经 requireApproval 审批并写入审计事件

## 适用场景

- 让 AI 助手在 Windows 桌面上执行受审批控制的点击与表单录入
- 自动化测试中按窗口白名单放行固定测试窗口
- 结合会话审计日志复盘 AI 的桌面操作轨迹

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: `dsh-click` 是面向 DeepSeek Harness 的 Windows 原生桌面控制插件。它通过 Windows UI Automation（UIA）无障碍树与窗口截图让模型看见桌面状态，再通过受审批保护的点击、输入
> L21: > 与官方内置 Computer Use（`ui-cua`）的关系：自 DSH `0.3.0-rc.3` 起官方内置 `ui-cua` 在 Windows 与 macOS 上默认开启。`dsh-click` 保留三条差异化安全约束

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-click 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2027-01-02"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-03 29 → 2027-01-02 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `15483ce5d696` · [字段定义](../../DATASET.md)*
