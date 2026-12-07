# shauryagangrade/awesome-ai-prompts

⭐ 82 · HTML · MIT · 推送 2026-12-04 · [GitHub](https://github.com/shauryagangrade/awesome-ai-prompts) · [官网](https://awesome-ai-prompts.vercel.app) · 个人维护

**给 AI 编程 agent 用户的可复制粘贴提示词清单**

以 Markdown 文件组织的提示词合集，按类别分目录存放，每条提示词为一个自包含的复制粘贴块，附带 [spec] 徽章标记多约束提示词。使用方式是浏览目录后把提示词粘贴进任意 AI 编程 agent。维护机制包括贡献流程、本地校验脚本（链接检查、一致性检查、markdownlint）、CI 门禁和基于 Python 脚本的静态目录网站构建，翻译由人工完成而非机器翻译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示词按类别组织为 Markdown 文件，含 [spec] 多约束格式
- 工具无关设计：可粘贴到 Claude、ChatGPT、Copilot、Cursor、opencode 等读取提示词的 agent
- CI 强制链接检查、markdownlint、gitleaks 等多项校验
- 由脚本生成静态目录网站，含 llms.txt agent 入口

## 适用场景

- 给 AI 编程 agent 找经过验证流程约束的提示词
- 让 agent 在修改代码前先读代码并给出 file:line 证据
- 为本仓库贡献新提示词时用现成的贡献流程提示词

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L16: A curated list of copy-paste AI prompts for **any developer who uses AI coding
> L287: ## Contents
> L43: - **Tool-agnostic** - works with Claude, ChatGPT, Copilot, Cursor, opencode,

## 星数曲线

```mermaid
xychart-beta
    title "shauryagangrade/awesome-ai-prompts 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-12-04", "2026-12-07"]
    y-axis "stars" 75 --> 83
    line [76, 77, 80, 81, 82, 82]
```

2026-11-07 76 → 2026-12-07 82（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `f5f317f8141c` · [字段定义](../../DATASET.md)*
