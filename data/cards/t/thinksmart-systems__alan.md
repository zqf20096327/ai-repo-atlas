# thinksmart-systems/alan

⭐ 16 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/thinksmart-systems/alan) · [官网](https://alanworks.app) · 组织维护

**把 agent 当作文件与进程的可编程个人计算环境**

基于 alan9 子构建的可编程个人计算环境，核心抽象是"一切皆文件，agent 亦然"：agent 以普通 Process 形式运行于 /proc，其状态通过 AgentFS 投影到 /agent/<pid>，包含 tape、请求、动作、checkpoint 等持久化执行证据。提供终端 Shell、单任务管道模式（stdin→stdout）、Skill 包管理（q 命令）与内存存储。CLI 通过 curl 脚本安装预编译二进制，亦可从 Rust 源码构建；仓库处于早期开发阶段，部分目标服务仅有契约实现，主动式个人计算仍是设计目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent Process 以文件布局投影（/proc、/agent/<pid>、AgentFS）
- 管道模式支持 git diff | alan 单任务执行并返回退出状态
- Skill 包经 q 命令在命名空间路径内安装，不接收原始宿主路径
-  governed/confined/trusted 三档信任姿态可通过 Shift+Tab 切换

## 适用场景

- 在终端里以进程/文件方式运行和管理 agent 任务
- 通过管道把文本任务交给 agent 并取回 stdout 结果
- 安装和管理可复用的 agent Skill 包

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22: Alan is a programmable personal computing environment. The repository is in
> L27: - an Agent Execution Engine that runs the AI Turing-machine loop and projects
> L68: An agent is an ordinary Process whose file layout follows the Agent Process

## 星数曲线

```mermaid
xychart-beta
    title "thinksmart-systems/alan 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 13, 14, 15, 16, 16]
```

2026-12-03 10 → 2027-01-02 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `696ad1134d24` · [字段定义](../../DATASET.md)*
