# vzwjustin/advisor

⭐ 12 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/vzwjustin/advisor) · 个人维护

**Claude Code 多智能体代码审查修复流水线 CLI**

基于 Claude Code 原生 TeamCreate/Agent/SendMessage 工具构建的代码审查与修复流水线：Opus 模型先做文件发现与 P1–P5 优先级排序，为每个 agent 生成专属提示词并全程在线调度；Haiku 探索池做只读结构发现，Sonnet 编码池执行修复。零外部 API 调用，全部经 Claude Code 运行。Rust 实现（advisor-rs crate、advisor CLI），支持 .advisorignore 排除、实时仪表盘、SARIF 输出与 GitHub Action 集成；面向使用 Claude Code 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Opus 策略者生成逐文件感知的 agent 提示词并全程调度、验证输出
- 三层团队：Opus 策略 + Haiku 探索池 + Sonnet 修复池，可回退两层模式
- 实时仪表盘（advisor ui）以事件流展示每次 spawn、报告与修复
- 输出 SARIF 2.1.0，可经 GitHub Action 上传至 Code Scanning

## 适用场景

- 在 Claude Code 内对当前目录或指定目录跑一轮多 agent 审查
- CI 中用 GitHub Action 上传 SARIF 审查结果
- 用仪表盘旁观流水线运行而不占用 Claude Code 前台

## 场景标签

`代码审查` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A one-command, Opus-led code review-and-fix pipeline for Claude Code. Opus
> L14: No external API calls. Runs entirely through Claude Code's native
> L22: |Role|Model|Agent type|Job|

## 星数曲线

```mermaid
xychart-beta
    title "vzwjustin/advisor 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-22", "2026-12-29"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-11-30 10 → 2026-12-29 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `437d05905037` · [字段定义](../../DATASET.md)*
