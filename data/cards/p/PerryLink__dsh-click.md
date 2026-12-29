# PerryLink/dsh-click

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-click) · [官网](https://www.npmjs.com/package/dsh-click) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供 Windows 桌面控制能力的插件**

面向 DeepSeek Harness 的 Windows 桌面控制社区插件，通过 Windows UI Automation 无障碍树与窗口截图提供 9 个观察与操作工具（截图、控件树读取、点击、输入、滚动、快捷键、应用启动）。所有写入动作默认经 requireApproval 审批门禁，并带 basedOn 观察新鲜度校验、进程身份双校验（PROCESS_CHANGED）与默认不抢前台（focusFallback: never）三条安全约束，动作写入会话审计事件。仅支持 Windows 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个桌面观察与操作工具：screen_shot/screen_read/click/type/scroll/key 等
- 写入动作默认审批门禁，观察与动作均写入审计事件
- basedOn 新鲜度门禁与进程身份双校验防止误操作
- 默认不抢前台焦点（focusFallback: never）

## 适用场景

- 让模型在受审批控制下操作 Windows 桌面应用
- 自动化测试或固定表单录入时按窗口白名单放行
- 结合审计日志复盘自动化操作轨迹

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: `dsh-click` 是面向 DeepSeek Harness 的 Windows 原生桌面控制插件。它通过 Windows UI Automation（UIA）无障碍树与窗口截图让模型看见桌面状态，再通过受审批保护的点击、输入
> L21: > 与官方内置 Computer Use（`ui-cua`）的关系：自 DSH `0.3.0-rc.3` 起官方内置 `ui-cua` 在 Windows 与 macOS 上默认开启。`dsh-click` 保留三条差异化安全约束

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-click 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-28", "2026-12-29"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-30 28 → 2026-12-29 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4e317d5212d8` · [字段定义](../../DATASET.md)*
