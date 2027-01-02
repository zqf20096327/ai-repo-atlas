# dean0x/skim

⭐ 32 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dean0x/skim) · [官网](https://dean0x.github.io/x/skim/) · 个人维护

**为 AI 编码代理压缩代码上下文、降低 token 消耗的 CLI 工具**

面向编码代理的上下文优化 CLI，基于 tree-sitter 为 18 种语言提供真实解析器。读取代码时输出结构大纲、函数签名、定义优先的搜索结果、调用图与变更热力图，并压缩命令输出（测试、git log、编译器日志等）为关键行。支持按 token 预算降级视图粒度，skim init 一条命令为 Claude Code、Codex、Cursor 等多个代理配置读取方式。以单个 Rust 二进制分发，无账号无遥测。npm、cargo、Homebrew 三种安装方式，Cargo 需 Rust 1.89+。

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

- 18 语言的 tree-sitter 解析，输出大纲/签名/符号视图与 token 预算模式
- skim init 自动发现并配置 Claude Code、Codex、Cursor 等 13 个代理
- 调用图、循环依赖检测与文件变更热力图
- 压缩 cargo test、git log、docker/kubectl 等命令输出，失败时保留完整输出

## 适用场景

- 让编码代理在读取大型代码库时消耗更少上下文 token
- 给代理配置按定义优先的代码搜索方式
- 在编辑前查看调用关系与高变更风险文件

## 场景标签

 · 领域:开发者工具/AI 编码代理生态

## 证据(README 行号)

> L10: Every file your agent opens and every log it scrolls through eats the context you need for the real work. Skim give
> L103: One command, no questions. `skim init` finds your agents and teaches them to read structure without the bodies and

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/skim 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-04 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `945bb7d0fff3` · [字段定义](../../DATASET.md)*
