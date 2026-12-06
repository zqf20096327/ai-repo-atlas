# cortexkit/aft

⭐ 350 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/cortexkit/aft) · [官网](https://discord.gg/DSa65w8wuf) · 组织维护

**给编码 agent 提供结构化代码读写与环境运行工具**

AFT 是一个 Rust 二进制工具，作为插件接入 OpenCode、Pi、OMP 等编码 agent 宿主，替换宿主内置的 read/edit/bash 等工具槽并提供 aft_ 工具族。功能分为三部分：感知（文件大纲、符号缩放、语义检索、调用图、代码健康报告）、行动（符号级编辑、批量事务、AST 结构化替换、import 整理）、环境（后台 bash 任务、PTY 会话、输出压缩、撤销栈）。通过 npx setup 自动检测已装宿主并配置，支持 tree-sitter 解析的约 28 种语言。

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

- 接入 OpenCode/Pi/OMP 宿主，hoist 内置工具槽并新增 aft_ 工具族
- 语义检索支持本地、OpenAI 兼容或 Ollama 嵌入后端
- 符号级编辑、多文件事务与 AST 结构化搜索替换，每次修改解析、格式化并备份
- 后台 bash 任务、PTY 交互会话与多级输出压缩

## 适用场景

- 让编码 agent 按符号编辑代码而不是整文件读写
- 为 agent 提供语义代码检索与调用图分析
- 让 agent 在后台跑长任务并压缩冗长 CLI 输出

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L41: AFT ships as a Rust binary with thin adapters for OpenCode, Pi, and OMP (oh-my-pi). It **hoists the host's built-in
> L47: |**OpenCode**|Native adapter|`@cortexkit/aft-opencode`|`disabled_tools`, `indexes`, `edit_mode`|
> L97: - **`aft_search`**: find code by *meaning* when grep keywords fall short. Hybrid semantic + lexical retrieval over 

## 星数曲线

```mermaid
xychart-beta
    title "cortexkit/aft 星数(近 15 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 331 --> 351
    line [332, 334, 337, 340, 341, 342, 344, 345, 347, 348, 349, 350, 349, 350, 350]
```

2026-11-06 332 → 2026-12-06 350（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bdb4a87dc7aa` · [字段定义](../../DATASET.md)*
