# PerryLink/dsh-click

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-click) · [官网](https://www.npmjs.com/package/dsh-click) · 个人维护 · 中文 README

**给 DeepSeek Harness 提供审批门控 Windows 桌面控制的插件**

面向 DeepSeek Harness（DSH）的 Windows 桌面控制插件：通过 UIA 无障碍树与窗口截图提供 9 个观察/操作工具（screen_read、screen_shot、click、type、scroll、key、app_launch 等），写入动作默认经用户审批，并执行 basedOn 观察新鲜度校验、进程身份双校验（PROCESS_CHANGED）与默认不抢前台策略，动作写入会话审计事件。仅支持 win32，需 DSH >=0.4.0-alpha.1 与 Node >=24.9.0，经 `dsh plugin` 命令安装，社区插件与官方 ui-cua 功能重叠。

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

- 观察→校验→审批→执行→审计闭环，写入动作默认 requireApproval
- basedOn 新鲜度门禁：界面漂移或观察过期直接拒绝执行
- 进程身份双校验（PID + 映像路径），窗口被替换即返回 PROCESS_CHANGED
- 默认 focusFallback: never，后台任务不抢占键盘焦点

## 适用场景

- 让 AI agent 在 Windows 桌面上点击、输入、启动应用完成自动化任务
- 自动化测试或固定表单录入场景按窗口白名单免审批放行
- 结合审计日志与会话回放核查 agent 的桌面操作轨迹

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: `dsh-click` 是面向 DeepSeek Harness 的 Windows 原生桌面控制插件。它通过 Windows UI Automation（UIA）无障碍树与窗口截图让模型看见桌面状态，再通过受审批保护的点击、输入
> L13: > 社区插件，与 DeepSeek 官方无关。唯一上游仓库：PerryLink/dsh-click（Gitee 镜像）。
> L85: DSH `>=0.4.0-alpha.1 <0.5.0-0` · Node `>=24.9.0 <25` · 平台 `win32` · 协议 `harness-profile` · 许可证 `Apache-2.0`

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-click 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-27 28 → 2026-12-26 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `944efeeda067` · [字段定义](../../DATASET.md)*
