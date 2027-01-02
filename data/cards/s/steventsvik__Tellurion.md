# steventsvik/Tellurion

⭐ 153 · Zig · MIT · 推送 2026-12-31 · [GitHub](https://github.com/steventsvik/Tellurion) · [官网](https://steventsvik.github.io/Tellurion/) · 个人维护

**macOS 上统一查看与管控多个编码 agent 的终端**

基于 Ghostty 的 macOS 原生终端，将 Claude Code、Codex 等命令行编码 agent 汇总到一个 Mission Control 界面，显示各项目里每个 agent 的当前任务与等待状态，可从侧边栏、通知或手机批准/拒绝操作。提供实时编辑器查看 agent 改动、按 git 仓库聚合的变更收件箱、GitHub/Linear 议题一键派发任务、安全测试、预算与规则限制等功能。要求 Apple silicon 与 macOS 13+，MIT 许可，无账号与遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mission Control 汇总各项目 agent 的任务、耗时与等待状态
- 实时编辑器与代码地图展示 agent 正在读写的内容
- 按仓库聚合变更收件箱：评论回传 agent、提交、开 PR、撤销回合
- 支持预算上限、禁止规则、定时任务与手机端 Tailscale 访问

## 适用场景

- 同时在多个项目跑 Claude Code 和 Codex，统一查看进度
- 从 GitHub/Linear 议题一键启动 agent 分支任务
- 在本地 Mac 上对应用做安全测试并让 agent 修复
- 离线时在本地模型上运行对话或 Codex

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L1: Tellurion: the macOS terminal built for coding agents
> L5:  Tellurion is a free macOS terminal that shows what Claude Code, Codex and your other agents are doing, live,
> L96: They run unchanged, on your own accounts. Any other command-line tool runs too: underneath,

## 星数曲线

```mermaid
xychart-beta
    title "steventsvik/Tellurion 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 143 --> 154
    line [144, 151, 152, 153, 153]
```

2026-12-03 144 → 2027-01-02 153（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `17f566fa1930` · [字段定义](../../DATASET.md)*
