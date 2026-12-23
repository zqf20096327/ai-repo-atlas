# PerryLink/dsh-click

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-click) · [官网](https://www.npmjs.com/package/dsh-click) · 个人维护 · 中文 README

**DeepSeek Harness 的 Windows 桌面控制插件：审批门禁的点击输入**

面向 DeepSeek Harness 的 Windows 原生桌面控制插件，社区维护、与官方无关。通过 Windows UI Automation 无障碍树与窗口截图让模型观察桌面，提供 screen_shot/screen_read/screen_find/app_list 四个只读工具和 click/type/scroll/key/app_launch 五个写入工具。安全机制包括 basedOn 观察新鲜度门禁、进程身份双校验（PROCESS_CHANGED）、默认不抢前台与写入动作强制审批，并将观察与动作写入会话审计事件。仅支持 win32，需 Node >=24.9，DSH 0.3.0-rc.4 至 0.4 之前版本。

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

- 9 个桌面观察与操作工具，基于 Windows UIA 无障碍树与截图双通道
- basedOn 新鲜度门禁：窗口变化后动作被拒绝并要求重新观察
- 进程身份双校验与默认不抢前台（focusFallback: never）
- 写入动作默认强制审批并写入审计事件

## 适用场景

- 让 AI 模型代为操作 Windows 桌面应用完成表单录入
- 自动化测试中对特定窗口放行免审批操作
- 结合审计日志复盘模型的桌面自动化轨迹

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: `dsh-click` 是面向 DeepSeek Harness 的 Windows 原生桌面控制插件。它通过 Windows UI Automation（UIA）无障碍树与窗口截图让模型看见桌面状态，再通过受审批保护的点击、输入
> L21: > 与官方内置 Computer Use（`ui-cua`）的关系：自 DSH `0.3.0-rc.3` 起官方内置 `ui-cua` 在 Windows 与 macOS 上默认开启。`dsh-click` 保留三条差异化安全约束

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-click 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-23"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-24 27 → 2026-12-23 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cd73841cf3b8` · [字段定义](../../DATASET.md)*
