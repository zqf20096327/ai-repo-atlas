# cortexkit/aft

⭐ 354 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/cortexkit/aft) · [官网](https://discord.gg/DSa65w8wuf) · 组织维护

**给编码 agent 提供 IDE 级代码工具的插件**

AFT 是一个面向编码 agent 的工具层，以 Rust 二进制形式发布，通过适配器接入 OpenCode、Pi、OMP 等宿主，替换宿主内置的 read/write/edit/bash 等工具槽位并新增 aft_ 系列工具。能力覆盖符号级大纲与定位、混合语义+词法检索、调用图分析、AST 结构化搜索替换、模糊编辑与多文件事务、后台任务、PTY 会话与输出压缩、撤销栈。支持 30 余种语言的outline/edit/AST 能力，检索支持本地、OpenAI 兼容或 Ollama 嵌入后端。无独立卸载 CLI，需手动移除注册与配置。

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

- 符号级编辑、AST 搜索替换与调用图/影响分析
- 混合语义+词法代码检索，支持本地/OpenAI 兼容/Ollama 嵌入后端
- 后台任务、PTY 会话与多级输出压缩
- trigram 索引 grep/glob，遵循 .gitignore 与 .aftignore

## 适用场景

- 让 OpenCode/Pi agent 用符号级编辑替代整文件读取
- 给编码 agent 添加语义代码搜索和调用图分析
- 压缩测试/安装命令的长输出以节省 token

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L31: AFT gives it the real thing. It sits between an agent's reasoning and your codebase as a **sensorimotor cortex**, t
> L41: AFT ships as a Rust binary with thin adapters for OpenCode, Pi, and OMP (oh-my-pi). It **hoists the host's built-in
> L97: - **`aft_search`**: find code by *meaning* when grep keywords fall short. Hybrid semantic + lexical retrieval over 

## 星数曲线

```mermaid
xychart-beta
    title "cortexkit/aft 星数(近 14 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 339 --> 355
    line [340, 341, 342, 344, 345, 347, 348, 349, 350, 349, 350, 353, 354, 354]
```

2026-11-11 340 → 2026-12-10 354（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `062d51839a22` · [字段定义](../../DATASET.md)*
