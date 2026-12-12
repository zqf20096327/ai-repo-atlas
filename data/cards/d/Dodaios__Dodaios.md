# Dodaios/Dodaios

⭐ 488 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/Dodaios/Dodaios) · [官网](https://dodaios.ai) · 个人维护

**本地桌面助手：统一指挥多个编程 Agent 的编排工具**

本地安装的开源桌面应用（含无头服务器模式），把用户已订阅的多个编程 Agent 与模型置于一个可对话的助手之下统一调度。关键机制：语音（唤醒词/听写）或文字输入转化为基于代码库的任务简报，在隔离 Git worktree 中并行运行最多四条编程线程；对每个 Agent 的改动独立扫描 diff（删除测试、静默 lint、CI 状态）后给出裁定；并基于用户过往 PR 与记忆自调优提示词与召回参数，由固定的 judge kernel 评估改动。限制：部分功能带 Preview 标记，安装包尚未代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 开箱支持 10 个编程 Agent CLI 与 11 类模型提供方
- diff 扫描 + GitHub CI 检查的编程任务独立核验
- 基于自身过往任务测量的自调优循环（固定 judge kernel，可 Stop/Take back/Lock）
- 本地优先：聊天、记忆与文件以文件形式留在本机

## 适用场景

- 在多个 AI 工具间减少手工复制粘贴与上下文搬运
- 并行运行多个编程 Agent 并统一检查其产出
- 通过语音/听写驱动编程任务而无需切换窗口
- 在手机、Telegram 或 Slack 上远程跟进任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L53: Dodaios is a locally installed, open-source desktop app (and headless server) for Windows, macOS and Linux. Instead
> L65: Out of the box it works with **10 coding agents** (Claude Code, Codex, Cursor CLI, OpenCode, Kimi Code, GLM Coding 

## 星数曲线

```mermaid
xychart-beta
    title "Dodaios/Dodaios 星数(近 26 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 348 --> 497
    line [360, 361, 365, 371, 377, 386, 389, 404, 421, 437, 445, 449, 453, 455, 459, 460, 462, 465, 469, 473, 475, 477, 480, 482, 483, 485]
```

2026-11-10 360 → 2026-12-09 485（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0823601ccffb` · [字段定义](../../DATASET.md)*
