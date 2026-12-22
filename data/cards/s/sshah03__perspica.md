# sshah03/perspica

⭐ 46 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/sshah03/perspica) · [官网](https://sshah03.github.io/perspica/) · 个人维护

**本地无需 LLM 的代码变更审查工具，可选 LLM 学习测验**

Rust 编写的本地二进制工具，用 tree-sitter 解析 diff 前后两个版本，区分真实逻辑变更与机械噪音（重命名、格式化、移动），指出普通 diff 隐藏的问题（残留旧引用、未更新的调用、遗留无用代码），并生成阅读顺序。核心功能完全离线、无 API key、输出确定性，官方报告在 241 个公开 PR 上 92% 的调用经编译器索引验证。可选接入 LLM 做意图分组、风险评级、摘要，以及 Learn 标签页生成概念讲解与测验。支持 12 种语言解析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 无 LLM 的确定性 diff 语义分析，本地二进制约几百毫秒响应
- 识别重命名、签名变更、跨文件移动等并标记 diff 隐藏的隐患
- 可选 LLM 后端：Claude Code / ANTHROPIC 或 OPENAI API key / Ollama 本地模型
- Learn 标签页生成概念讲解、图表/动画与测验，结果存于 .git/perspica/

## 适用场景

- 合并 PR 前审查变更的真实影响与阅读顺序
- 复盘自己用 Claude Code/Codex 完成的改动中哪些是自己要求、哪些是 agent 自行决定
- 通过 Learn 测验理解变更背后的概念后再生效合并
- 无网络、无 API key 环境下做本地代码审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9:  Review code changes by what they do, locally and without an LLM. Add one if you like, to group the changes by inten
> L16: All of that is done without an LLM. perspica parses both versions with tree-sitter and follows the calls between th
> L18: An LLM is an optional, but useful, extra. It groups the changes by intent, rates the risk of each group, writes a s

## 星数曲线

```mermaid
xychart-beta
    title "sshah03/perspica 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 41 --> 47
    line [42, 43, 42, 44, 46, 46]
```

2026-11-23 42 → 2026-12-22 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f7e07bc42928` · [字段定义](../../DATASET.md)*
