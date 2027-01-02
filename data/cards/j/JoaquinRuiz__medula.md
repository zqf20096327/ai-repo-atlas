# JoaquinRuiz/medula

⭐ 14 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/JoaquinRuiz/medula) · [官网](https://www.youtube.com/watch?v=FIOXJXRfsZQ) · 个人维护 · 中文 README

**多编码智能体并行写同一仓库的冲突裁决内核与可复现实验**

两部分内容：一是六个任务、六种协调模式的可复现实验矩阵，测量多个 Claude Code 会话并行开发时的协作表现，所有运行的会话记录、diff、评测与内核决策均以原始数据发布；二是 Médula 内核本体，通过 PreToolUse hook 在每次写入前询问快速判定器是否冲突，不确定时升级到慢路径。无 API key 时退化为按文件锁。提供 CLI（init/servir/htop），MIT 许可，测试离线运行无需密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写入前 hook 拦截 + 快/慢双路判定器架构，无 key 时退化为按文件锁
- 六任务×六模式实验矩阵，原始运行数据（SQLite 决策记录）全部发布
- 校准集：100 对样本上 Jev/Haiku/Sonnet 判定精度数据公开
- CLI 含 init/servir/htop，uv 安装，开放新判定器与场景的贡献接口

## 适用场景

- 多个 Claude Code 会话同时在同一仓库开发时避免互相踩踏
- 复现或扩展多智能体协调模式的对比实验
- 接入自定义判定模型参与冲突判定校准

## 场景标签

`多智能体` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L7: A small, fully reproducible lab for measuring how coding agents coordinate, and **Médula**, a kernel
> L56: Médula works with any repository where you run several Claude Code sessions at once. Install the CLI with

## 星数曲线

```mermaid
xychart-beta
    title "JoaquinRuiz/medula 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c0e9362c4574` · [字段定义](../../DATASET.md)*
