# can1357/llm-git

⭐ 63 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/can1357/llm-git) · 个人维护

**为开发者用 LLM 生成 Conventional Commits 提交信息的 CLI 工具**

以 CLI 形式分发的 git 辅助工具：读取暂存 diff 并经 LLM 生成带 type/scope 的 Conventional Commits 提交信息（≤72 字符），支持将大改动拆分为多个原子提交的 compose 模式、将全量历史改写为 conventional commits 的 rewrite 模式（自动备份），并按 Keep a Changelog 格式维护 CHANGELOG.md（含 monorepo 路由与去重）。另有不经 LLM 调用的 --fmt 格式化提交模式，覆盖多语言/配置文件的等价排版识别。需 Python 3.14+、Git 与外部 API 访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 git diff 生成规范 Conventional Commits，支持 compose 拆分与历史 rewrite（自动备份）
- 支持 Anthropic、OpenAI、OpenRouter 或任意 OpenAI 兼容 API，默认指向本地 LiteLLM 代理
- 自动维护 CHANGELOG.md，含 monorepo 路由、语义去重与类别映射
- --fmt 模式不经 LLM 识别并单独提交格式化改动，覆盖数十种语言与配置格式

## 适用场景

- 让提交信息统一符合 Conventional Commits 规范
- 把一次大规模暂存改动拆成多个逻辑原子提交
- 为存量仓库批量改写历史提交信息
- 在 monorepo 中自动维护多份 CHANGELOG.md

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10:  Generates conventional commits from git diffs using Claude AI or any OpenAI-compatible API.
> L20: - **Any LLM provider** — Works with Anthropic, OpenAI, OpenRouter, or any OpenAI-compatible API
> L207: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "can1357/llm-git 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-29"]
    y-axis "stars" 59 --> 64
    line [60, 61, 60, 62, 63, 63]
```

2026-10-27 60 → 2026-11-29 63（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `83c4424ac6c8` · [字段定义](../../DATASET.md)*
