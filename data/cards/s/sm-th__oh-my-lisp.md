# sm-th/oh-my-lisp

⭐ 20 · Clojure · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/sm-th/oh-my-lisp) · [官网](https://oml.sh) · 个人维护

**给 AI agent 的可执行记忆库：EDN 数据+Lisp 函数经一个 MCP 工具共享**

OML 把一个 store 实现为纯文件目录：EDN 映射为对象、Markdown 为笔记，agent 通过单个 MCP 工具 eval 在沙箱中执行 Clojure 来读写。修正以新对象替代旧对象并保留历史，共享 store 中每次写入是一个 Git commit；多 agent 场景用分组与 HTTP 服务管理读写权限，类型与保存的查询也是对象，可在运行期扩展数据模型。状态为单机原型，非安全边界；沙箱无文件、进程、网络与 Java 访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单个 MCP 工具 eval，agent 以沙箱内 Clojure 读写 store
- 修正式版本模型：新对象替代旧对象，历史保留，冲突报告为 unresolved
- 共享 store 以 Git 仓库实现分组权限，每次写入为带作者的 commit
- 类型即对象，create! 校验必填字段与字段形状，运行期可更替类型

## 适用场景

- 为多个 agent 提供共享的、带历史与权限的可执行记忆
- 让 agent 在运行期扩展数据模型与保存查询
- 以 EDN/Markdown 纯文件形式管理 agent 协作数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Executable memory for AI agents. An OML store is a directory of plain
> L5: it with Clojure, evaluated in a sandbox, through one MCP tool, `eval`. Types,
> L69: serves the store as the MCP tool `eval` on stdio, with full access. Add that

## 星数曲线

```mermaid
xychart-beta
    title "sm-th/oh-my-lisp 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-21"]
    y-axis "stars" 13 --> 21
    line [14, 15, 16, 17, 19, 20, 20]
```

2026-11-22 14 → 2026-12-21 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c29dbb8a384b` · [字段定义](../../DATASET.md)*
