# cortexkit/aft

⭐ 354 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/cortexkit/aft) · [官网](https://discord.gg/DSa65w8wuf) · 组织维护

**为编码 agent 提供 IDE 式工具与 OS 层能力的插件**

AFT 是一个以 Rust 二进制发布的插件，介于 agent 推理与代码库之间，为 OpenCode、Pi、OMP（oh-my-pi）等宿主提供三类能力：感知层（符号大纲、按语义检索、调用图、代码健康检查、trigram 索引的 grep/glob）、行动层（按符号名编辑、AST 结构化搜索替换、多文件事务与回滚）、以及脑干层（后台 bash 任务、PTY 会话、输出压缩、撤销栈）。安装时通过 setup 自动检测宿主并替换其内置工具槽位。支持约 30 种语言的结构化操作，语义检索需配置嵌入后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 aft_outline/aft_search/aft_callgraph 等符号级代码感知工具
- ast_grep 结构化搜索替换与符号级编辑、多文件事务与原子回滚
- 后台任务、PTY 会话与多级输出压缩，任务可跨重启存活
- 支持 TypeScript/Python/Rust/Go 等约 30 种语言的 outline/edit/AST 操作

## 适用场景

- 让编码 agent 通过语义检索和调用图理解大型代码库结构
- 让 agent 执行按符号名的精确编辑与跨文件重构
- 管理 agent 的长时后台任务与交互式终端会话
- 压缩测试/安装等命令输出以减少 token 消耗

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L31: AFT gives it the real thing. It sits between an agent's reasoning and your codebase as a **sensorimotor cortex**, t
> L41: AFT ships as a Rust binary with thin adapters for OpenCode, Pi, and OMP (oh-my-pi). It **hoists the host's built-in

## 星数曲线

```mermaid
xychart-beta
    title "cortexkit/aft 星数(近 13 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13"]
    y-axis "stars" 340 --> 355
    line [341, 342, 344, 345, 347, 348, 349, 350, 349, 350, 353, 354, 354]
```

2026-11-14 341 → 2026-12-13 354（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `428bfbb6d975` · [字段定义](../../DATASET.md)*
