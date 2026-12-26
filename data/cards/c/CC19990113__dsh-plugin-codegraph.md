# CC19990113/dsh-plugin-codegraph

⭐ 25 · TypeScript · MIT · 推送 2026-11-09 · [GitHub](https://github.com/CC19990113/dsh-plugin-codegraph) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供 agent 用代码结构查询工具的插件**

面向 DeepSeek Harness（dsh）宿主的插件，向 agent 提供两个工具：codegraph 提供 10 种只读操作（查声明位置、调用者、被调用者、影响面、符号间路径等），codegraph_index 负责构建与刷新基于 tree-sitter 的本地索引。增量解析只重析改动文件（示例工作区 991ms 降至 45ms），大工作区转入后台任务，文件监听与新建会话自动建索引，内置中文任务词到英文标识符的映射。索引格式与 codegraph CLI 的 schema v4 互通。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- codegraph 十种只读结构查询操作与 codegraph_index 独立索引工具
- 按 mtime+size 的增量解析缓存，重复索引 991ms→45ms（337 文件工作区）
- 支持 18 种语言 grammar，随插件内置、懒加载
- 中文任务描述自动映射英文标识符候选，支持 codegraph CLI 索引互通

## 适用场景

- 让编辑代码的 agent 回答符号声明位置与调用关系
- 改动前评估影响的波及范围
- 中文描述的开发任务下定位相关代码

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: Gives the agent two tools — `codegraph` and `codegraph_index` — so it can ask **where is this declared**, **who call
> L22: A symbol graph answers all of it from one cheap lookup. This plugin ships both halves: a **store** that serves quer

## 星数曲线

```mermaid
xychart-beta
    title "CC19990113/dsh-plugin-codegraph 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 26
    line [18, 21, 22, 23, 24, 25, 25]
```

2026-11-27 18 → 2026-12-26 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f7397598a43a` · [字段定义](../../DATASET.md)*
