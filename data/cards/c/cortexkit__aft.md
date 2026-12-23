# cortexkit/aft

⭐ 357 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cortexkit/aft) · [官网](https://discord.gg/DSa65w8wuf) · 组织维护

**为 OpenCode/Pi 编码 agent 提供符号级编辑、语义搜索等 IDE/OS 工具**

AFT 是 Rust 二进制形式的编码 agent 工具层，通过插件接入 OpenCode、Pi、OMP 宿主，替换其内置 read/edit/grep/bash 等工具，改为基于 tree-sitter 解析、索引搜索与符号感知的实现，并提供 aft_outline、aft_search、aft_callgraph 等扩展工具。安装通过 npx setup 自动检测宿主并配置，也支持手动注册插件；aft 二进制首次运行时自动下载，或经 AFT_BINARY_PATH 指定自建版本。支持 20 余种语言的 outline、编辑、AST 与语义检索，能力程度因语言而异。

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

- 符号级编辑：按名称替换、批量编辑、多文件事务与 AST 结构化搜索替换
- 混合语义+词法代码检索，支持本地、OpenAI 兼容或 Ollama 嵌入后端
- 后台 bash 任务、PTY 会话与多级输出压缩
- 每次修改解析、格式化、备份，含 undo 栈与检查点恢复

## 适用场景

- 让 OpenCode/Pi agent 以符号而非行号方式编辑代码
- 为 agent 提供语义代码搜索与调用图分析
- 压缩 bash 输出降低 agent token 消耗

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L31: AFT gives it the real thing. It sits between an agent's reasoning and your codebase as a **sensorimotor cortex**, t
> L41: AFT ships as a Rust binary with thin adapters for OpenCode, Pi, and OMP (oh-my-pi). It **hoists the host's built-in
> L47: |**OpenCode**|Native adapter|`@cortexkit/aft-opencode`|`disabled_tools`, `indexes`, `edit_mode`|

## 星数曲线

```mermaid
xychart-beta
    title "cortexkit/aft 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 347 --> 358
    line [348, 349, 350, 349, 350, 353, 354, 355, 356, 355, 356, 357, 357]
```

2026-11-24 348 → 2026-12-23 357（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6aa88d3fbeb1` · [字段定义](../../DATASET.md)*
