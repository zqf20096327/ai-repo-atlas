# PerryLink/dsh-click

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-click) · [官网](https://www.npmjs.com/package/dsh-click) · 个人维护 · 中文 README

**给 DeepSeek Harness 加 Windows 桌面控制能力的社区插件**

面向 DeepSeek Harness 的 Windows 原生桌面控制插件，通过 Windows UI Automation 无障碍树与窗口截图向模型提供桌面观察，并提供点击、输入、滚动、按键、应用启动等 9 个工具。安全机制包括 basedOn 观察新鲜度门禁、进程身份双校验（PROCESS_CHANGED）、默认不抢前台与写入动作审批门禁，观察与动作写入会话审计事件。仅支持 Windows，依赖 Node 24.x 与 DSH 0.4.x，通过 dsh plugin 命令安装。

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

- 无障碍树 + 截图双通道观察，纯文本与多模态模型均可使用
- basedOn 新鲜度门禁与进程身份双校验防止误操作
- 写入动作默认审批门禁，focusFallback 默认 never
- 9 个工具、17 个配置键，观察与动作写入审计事件

## 适用场景

- 让模型代为操作 Windows 桌面应用完成表单录入
- 固定窗口白名单免审批的自动化测试场景
- 结合审计日志复盘模型自动化操作轨迹

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: `dsh-click` 是面向 DeepSeek Harness 的 Windows 原生桌面控制插件。它通过 Windows UI Automation（UIA）无障碍树与窗口截图让模型看见桌面状态，再通过受审批保护的点击、输入
> L87: DSH `>=0.4.0-alpha.1 <0.5.0-0` · Node `>=24.9.0 <25` · 平台 `win32` · 协议 `harness-profile` · 许可证 `Apache-2.0`

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-click 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-28"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30]
```

2026-11-29 28 → 2026-12-28 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `28ce9d38c5ca` · [字段定义](../../DATASET.md)*
