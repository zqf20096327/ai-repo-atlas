# dean0x/skim

⭐ 32 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/dean0x/skim) · [官网](https://dean0x.github.io/x/skim/) · 个人维护

**为编码 agent 压缩上下文的 CLI：代码/搜索/调用图省 token**

基于 tree-sitter 的 Rust CLI，为编码 agent 减少上下文 token：按签名/结构模式读取代码、定义优先的代码搜索、调用图与循环检测、git 变更热区分析，以及过滤命令输出（测试/git log/编译器只留关键行）。支持 18 种语言，可设 token 预算自动选最丰富视图。skim init 一次为多个编码 agent 配置读取与搜索规则。单二进制，无账号、无遥测。通过 npm/cargo/Homebrew 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 签名模式读取：Hono 源码 707,623 token 压缩为 24,280 token
- 18 种语言的 tree-sitter 解析与定义优先搜索
- 调用图、import 循环检测与变更热区（heatmap）分析
- skim init 一条命令为 Claude Code/Codex/Gemini 等多个 agent 配置

## 适用场景

- 让编码 agent 用更少 token 读大型代码库
- agent 运行测试/编译后只读关键错误行而非全量输出
- 编辑前查看调用方与高风险文件，避免破坏依赖
- 按 token 预算生成最合适粒度的代码视图

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Skim reads code the way a senior engineer does: the structure first, then the one function that matters. It also gi
> L103: ## Set up your agents
> L105: One command, no questions. `skim init` finds your agents and teaches them to read structure without the bodies and

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/skim 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-27"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-28 31 → 2026-12-27 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `61fdfe1abf82` · [字段定义](../../DATASET.md)*
