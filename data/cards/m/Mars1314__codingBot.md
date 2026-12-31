# Mars1314/codingBot

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Mars1314/codingBot) · [官网](https://maban.opengg.site/) · 个人维护 · 中文 README

**本地 AI 编程桌面应用：班头拆解派工，工人在隔离 worktree 并行写码**

基于 Electron + Node.js + MCP 的本地 AI 编程桌面应用。班头（前沿模型）负责拆解需求、写工单、按真实 diff 验收，工人（低价模型）在独立 git worktree 中并行写代码，可配置并发（任务 1-16、工人合计 1-64）。支持带队/单干两种模式、断线自动退避重试、进度可视化、内置浏览器操作网页、Windows 桌面操控、Office 文档读写、一键合并与多任务文件协调。面向需要控制 API 费用的开发者的本地优先工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 班头 + 工人多模型架构：工单依赖编排（dispatch_batch/dependsOn/wait_workers）
- git worktree 隔离并行开发，完成后一键合并，冲突完整回滚
- 内置浏览器面板可登录、点击、上传，每步核对页面变化
- 断线自愈退避重试（2/4/8…秒，最长 30 分钟）与续跑

## 适用场景

- 多个开发任务并行推进且互不干扰
- 用班头贵模型 + 工人便宜模型组合降低 API 开销
- 让 AI 操作网页或桌面软件完成编码相关任务
- 定时任务与项目提交后的主动检查

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **班头（前沿模型）负责拆解需求、写工单、按真实 diff 验收；工人（便宜模型）在隔离 Git worktree 里并行写代码。**
> L4: > 一个能真正省下 API 费用、看得见进度的本地 AI 编程桌面工作台（Electron + Node.js + MCP）。

## 星数曲线

```mermaid
xychart-beta
    title "Mars1314/codingBot 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `de2d0b427e20` · [字段定义](../../DATASET.md)*
