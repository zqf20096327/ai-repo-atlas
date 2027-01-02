# omribenami/Omarchy-AI

⭐ 10 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/omribenami/Omarchy-AI) · 个人维护

**为 Omarchy 桌面打造的语音/文本 Agent 助手，控制系统执行任务**

面向 Omarchy（Arch + Hyprland）桌面的 agentic AI harness：通过唤醒词、快捷键或手机对话驱动，约 90 个类型化工具加 Omarchy 约 230 条系统命令，覆盖桌面/窗口/文件/浏览器/SSH/投屏操作。任务由 Task Runtime 规划分步执行并凭终端输出、退出码等证据判定完成；风险级命令（安装、删除、root）需用户批准。需 Vercel AI Gateway key，支持 OpenAI Live 与 Gemini Live 为可选通道。当前状态 pre-alpha，Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 约 90 个类型化工具与 Omarchy 约 230 条系统命令统一入口
- Task Runtime 按证据（命令、退出码、diff、测试）验证任务完成
- 风险分级（LOW 到 BLOCKED）与批准信封机制，root 需点击确认
- 支持手机/Android TV 投屏与远程语音操控

## 适用场景

- 用语音诊断并修复 nginx、蓝牙等服务问题
- 委托 Agent 运行测试、修复失败用例并保留 git 回滚点
- 设置定时巡检（如每日检查磁盘空间并告警）
- 从手机或会议室电视远程操控桌面电脑

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L63: **Omarchy AI** is an agentic AI harness built specifically for
> L67: the TV across the room, and it does the work: it plans, uses real tools on
> L68: your machine, and marks a job complete only from evidence.

## 星数曲线

```mermaid
xychart-beta
    title "omribenami/Omarchy-AI 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-10-24", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-07"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 4, 4]
```

2026-10-18 3 → 2026-11-07 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9057729558d6` · [字段定义](../../DATASET.md)*
