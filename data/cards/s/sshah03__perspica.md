# sshah03/perspica

⭐ 43 · Rust · MIT · 推送 2026-11-26 · [GitHub](https://github.com/sshah03/perspica) · [官网](https://sshah03.github.io/perspica/) · 个人维护

**面向 PR 作者与评审者的代码变更意图审查与学习 CLI 工具**

Rust 编写的单二进制 CLI：基于 tree-sitter 解析 diff 前后两版并追踪调用关系，区分真实逻辑变更与格式化/重命名/生成文件等噪声，指出 diff 隐藏的问题（对已删除名字的引用、未更新的调用、遗留无用代码），并给出阅读顺序。LLM 分析为可选部分（Claude Code 登录、API key 或本地 Ollama），提供按意图分组、风险评估、摘要、概念课程与测验；支持 GitHub Action 在 PR 中发布审查与测验。beta 状态，0.x 行为可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地二进制基于 tree-sitter 分析，无需 API key，数百毫秒出结果
- 可选 LLM 分析：按意图分组、风险评级、摘要与测验
- Learn 标签页生成概念课程、图示与测验，先理解后合并
- 读取本地 Claude Code/Codex 会话，区分用户要求与 agent 自行决定的部分

## 适用场景

- 合并前审查自己或 agent 生成的代码变更
- 让代码评审者通过测验确认理解后再批准 PR
- 理解开源项目 pull request 中的关键概念

## 场景标签

`代码审查` `编码 Agent` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L16: Some of this can be done without an LLM. Perspica parses both versions with tree-sitter and follows the calls betwe
> L75: Everything above works on its own. The optional LLM analysis (`-s`, or **Analyze…** in the viewer) runs through Cla

## 星数曲线

```mermaid
xychart-beta
    title "sshah03/perspica 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-26", "2026-12-01"]
    y-axis "stars" 37 --> 44
    line [40, 38, 41, 42, 43, 43]
```

2026-10-29 40 → 2026-12-01 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `3957fd9b48d0` · [字段定义](../../DATASET.md)*
