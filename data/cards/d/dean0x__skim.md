# dean0x/skim

⭐ 32 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dean0x/skim) · [官网](https://dean0x.github.io/x/skim/) · 个人维护

**为编码 agent 压缩上下文的 CLI：用更少 token 读取代码**

基于 tree-sitter、用 Rust 编写的命令行工具，为编码 agent 优化输入上下文：以函数签名/结构大纲模式读取代码、按定义优先输出搜索结果、过滤命令输出（测试/git/编译器等只保留关键行）、提供调用图与变更热力图，支持 token 预算控制。覆盖 18 种语言。`skim init` 可为 Claude Code、Codex、Cursor 等 agent 自动配置读取与搜索方式。提供 npm、cargo、Homebrew 三种安装途径，单二进制、无账号无遥测。README 的准确性与 token 对比数据来自其自述的 14 任务评测。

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

- 18 种语言的解析器，签名模式可将代码库 token 量缩至 1/29（自述数据）
- 命令输出过滤：同命令同判定结果，只保留关键行
- 调用图、循环依赖检测与变更热力图
- skim init 一条命令为 10 种 agent 自动配置

## 适用场景

- 让编码 agent 在有限上下文窗口内读取大型代码库
- 压缩测试/构建等命令输出供 agent 阅读
- 修改代码前查看调用关系与易变更文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # Skim: by far the most advanced context optimization engine
> L10: Every file your agent opens and every log it scrolls through eats the context you need for the real work. Skim give
> L103: One command, no questions. `skim init` finds your agents and teaches them to read structure without the bodies and

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/skim 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-01"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-03 31 → 2027-01-01 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `02e6cb891cd9` · [字段定义](../../DATASET.md)*
