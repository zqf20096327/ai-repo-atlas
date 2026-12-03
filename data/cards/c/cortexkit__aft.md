# cortexkit/aft

⭐ 349 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/cortexkit/aft) · [官网](https://discord.gg/DSa65w8wuf) · 组织维护

**为编码 agent 提供结构化代码工具层的插件**

AFT 是面向 OpenCode、Pi、OMP 等编码 agent 宿主的插件：以 Rust 二进制形式提供，替换宿主内置的 read/edit/bash/grep 工具，并挂接 tree-sitter 解析、索引检索、输出压缩与符号级操作。功能分三部分：sensory（outline、语义搜索、调用图、代码健康报告）、motor（符号级编辑、多文件事务、AST 结构化替换）、brainstem（后台任务、PTY、输出压缩、撤销栈）。通过 npx setup 自动检测宿主并配置。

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

- 替换 OpenCode/Pi/OMP 宿主的内置 read/write/edit/bash/grep 工具槽位
- aft_search 提供语义+词法混合检索，支持本地/OpenAI 兼容/Ollama 嵌入后端
- 支持 20+ 语言的 outline、AST 结构化搜索替换与符号级编辑
- 后台 bash 任务、PTY 会话与多级输出压缩

## 适用场景

- 给 OpenCode/Pi 编码 agent 接入符号级代码编辑与语义检索工具
- 让 agent 在后台运行长任务并压缩 CLI 输出
- 按需生成代码库健康报告（LSP 错误、死代码、重复）

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L31: AFT gives it the real thing. It sits between an agent's reasoning and your codebase as a **sensorimotor cortex**, t
> L41: AFT ships as a Rust binary with thin adapters for OpenCode, Pi, and OMP (oh-my-pi). It **hoists the host's built-in
> L47: |**OpenCode**|Native adapter|`@cortexkit/aft-opencode`|`disabled_tools`, `indexes`, `edit_mode`|

## 星数曲线

```mermaid
xychart-beta
    title "cortexkit/aft 星数(近 15 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-29", "2026-12-03"]
    y-axis "stars" 331 --> 351
    line [333, 334, 332, 334, 337, 340, 341, 342, 344, 345, 347, 348, 349, 350, 349]
```

2026-10-31 333 → 2026-12-03 349（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `25fad9ae6c4a` · [字段定义](../../DATASET.md)*
