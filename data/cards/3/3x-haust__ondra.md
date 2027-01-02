# 3x-haust/ondra

⭐ 25 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/3x-haust/ondra) · [官网](https://axolotl.zip/ondra) · 个人维护 · 中文 README

**macOS/Win/Linux 的 AI 工作区：拆分任务、调用工具并核验结果**

Ondra 是一个面向终端用户与开发者的 AI 工作区应用：在单一对话中接收请求，拆分为并行运行的子任务，每个任务拥有独立会话与浏览器标签，通过截图、日志与测试记录核验完成情况后才交付。支持 worktree 隔离 Git 变更、按需询问用户决策、deep research 生成带引文报告、iOS 模拟器/Android 模拟器验证移动应用、定时例程与记忆功能。需在设置中连接模型账号（如 ChatGPT/Codex、Claude）方可使用；Mac 端需要辅助功能与屏幕录制权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 请求拆分为并行任务，画布展示任务连接与实时步骤
- 任务在独立浏览器标签内读取网页，密码仅经系统钥匙串填充、不进入模型
- 完成前在真实应用副本中检查改动，保留截图/日志并标记未核验项
- 支持 deep research 带引文报告、iOS/Android 模拟器任务与跨 Mac 连接

## 适用场景

- 把一个需求拆成多个子任务并行处理并逐项核验交付
- 让任务在自己的浏览器或模拟器里自动完成网页/移动端操作
- 连接 GitHub 在任务旁查看 PR 状态并回传评审意见
- 生成带引文来源的深度研究报告与 PDF

## 场景标签

`AI 助手` `浏览器自动化` `GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Put everything you want done in one chat. Ondra splits it into tasks and runs them side by side.
> L24: Main turns your request into tasks that run side by side, each following its part through. The canvas shows how Mai
> L155: Then open Ondra, connect a model account such as ChatGPT/Codex or Claude in Settings, choose a project and say wha

## 星数曲线

```mermaid
xychart-beta
    title "3x-haust/ondra 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-14", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 26
    line [6, 11, 24, 25, 25]
```

2026-12-04 6 → 2027-01-02 25（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a10dd4bf8c1a` · [字段定义](../../DATASET.md)*
