# magicdrive/ark

⭐ 27 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/magicdrive/ark) · 组织维护

**为 AI 编码代理提供代码符号解析与调用关系图的 MCP 服务器**

Ark 以单个静态二进制形式解析仓库，提取声明与引用，按各语言的作用域规则解析引用指向，并通过 MCP 将结果图提供给编码代理。代理可查询谁调用某函数、某改动影响范围、编辑前需读哪些代码，每条回答附带置信级别（exact/strong/candidate/unresolved）并统计未解析引用。支持 Go、TypeScript、Python、Java、Rust、PHP、Terraform 等 17 种语言，索引首次请求时构建并缓存到磁盘。限制：静态分析不做类型推断，接收者类型未本地写出时方法调用保持 candidate。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 21 个 MCP 工具：符号查找、调用关系追踪、变更影响分析、按 token 预算的聚焦上下文
- 每条解析结果携带置信级别，歧义名称返回声明列表而非静默选择
- 首个请求建索引，源码不变时复用，结果缓存于磁盘（多语言性能数据在 README 中列出）
- 不执行仓库代码、不发起外联网络连接，路径限制在服务根目录内

## 适用场景

- 让编码代理在大仓库中按符号与调用关系导航，而非全文搜索
- 修改函数前查询其调用者与被调用者的影响面
- 编辑前让代理只读取相关符号的聚焦上下文以节省上下文预算

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L9: Ark parses a repository, extracts its declarations and references, resolves
> L11: agents over the Model Context Protocol.
> L143: Ark's MCP server provides 21 tools. Reference with parameters and examples:

## 星数曲线

```mermaid
xychart-beta
    title "magicdrive/ark 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-23", "2026-12-25"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-26 26 → 2026-12-25 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3e194c34bc56` · [字段定义](../../DATASET.md)*
