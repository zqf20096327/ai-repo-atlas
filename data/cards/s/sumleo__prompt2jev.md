# sumleo/prompt2jev

⭐ 10 · Python · MIT · 推送 2026-09-21 · [GitHub](https://github.com/sumleo/prompt2jev) · 个人维护

**把自然语言/LLM 提示词转为 TypeSafe Jev 类型化决策的 Agent skill 与 CLI**

prompt2jev 是一个面向编程代理的 skill 与配套 CLI：接受三种输入——自然语言需求、已有提示词/模板、或运行该提示词的代码（读取 LLM 调用、解析器与分支逻辑），将其转换为 TypeSafe Jev 决策：类型化 state（choice/score/noul 问题）加可运行脚本。CLI 提供 validate（按 API 契约校验并 lint）、code（生成 Python/JavaScript/无依赖/curl 四种输出）与 template（5 个原型请求）。安装方式包括 Claude Code 插件、skills.sh、手动复制 skill 文件夹或 uv/pipx 安装 CLI；脚本本身仅需 Python 3.10+，调用 API 需 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种输入转 Jev 请求：自然语言、提示词、或现有代码中的 LLM 调用
- CLI validate 按 API 契约校验并对照官方文档 lint
- code 生成官方 SDK 的 Python/JavaScript、无依赖 Python 或 curl 请求
- 5 个原型模板：路由、护栏、评分、抽取、事实核查

## 适用场景

- 把现有 prompt-and-parse 流程迁移为类型化 Jev 决策与脚本
- 让 Claude Code 等代理读取代码库中的 LLM 调用并重写为可分支脚本
- 从自然语言需求出发设计分类/评分/判断决策

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L41: The skill teaches a coding agent to do the conversion; a bundled CLI checks and
> L47: - **Verify:** the dependency-free CLI validates the request against the API contract and
> L105: **Optional command on PATH** (the script itself needs only Python 3.10+):

## 星数曲线

```mermaid
xychart-beta
    title "sumleo/prompt2jev 星数(近 5 点)"
    x-axis ["2026-10-18", "2026-10-22", "2026-10-24", "2026-12-02", "2026-12-05"]
    y-axis "stars" 6 --> 11
    line [7, 8, 9, 10, 10]
```

2026-10-18 7 → 2026-12-05 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `060472b5b95a` · [字段定义](../../DATASET.md)*
