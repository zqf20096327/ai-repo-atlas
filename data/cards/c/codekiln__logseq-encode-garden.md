# codekiln/logseq-encode-garden

⭐ 13 · Alloy · 推送 2026-12-30 · [GitHub](https://github.com/codekiln/logseq-encode-garden) · [官网](https://codekiln.github.io/logseq-encode-garden/) · 个人维护

**个人知识园仓库：让 AI agent 基于笔记回答关于作者的问题**

这是维护者个人的知识花园（Knowledge Garden），以 Logseq 笔记仓库形式组织，包含页面与 journals。仓库内置各 AI 工具的配置文件与 Git hooks，通过 mise 脚本完成首次安装（安装固定的工具、生成各 AI 工具配置）。核心用法是克隆仓库后运行 ask-my-agent 技能，由用户自选的 agent（Claude Code/Codex/Cursor/Copilot 等兼容工具）读取园内页面回答并引用出处。GitHub Copilot 有免费层，其余工具需付费计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 rulesync 配置，支持 Claude Code/Codex CLI/Cursor/Copilot 等 AGENTS.md 兼容 agent
- ask-my-agent-anything-about-me 技能指导 agent 从园内页面回答并引用来源
- mise run setup 一键安装固定工具与 Git hooks 并生成各 AI 工具配置，可重复执行

## 适用场景

- 克隆仓库后向作者的 agent 提问了解其知识园内容
- 以 AGENTS.md 兼容 agent 浏览与检索个人笔记
- 参考该仓库搭建自己的 AI 可问答知识花园

## 场景标签

`知识库管理` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: My little Knowledge Garden
> L11: answered from the garden's own pages and journals:

## 星数曲线

```mermaid
xychart-beta
    title "codekiln/logseq-encode-garden 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-31"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-02 11 → 2026-12-31 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `569488833531` · [字段定义](../../DATASET.md)*
