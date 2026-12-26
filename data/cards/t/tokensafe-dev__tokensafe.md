# tokensafe-dev/tokensafe

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/tokensafe-dev/tokensafe) · [官网](https://tokensafe.dev) · 组织维护

**面向 AI 编码 agent 的本地基础设施：裁剪上下文、运行时验证、风险分级评审**

一个为 AI 编码 agent 提供本地安装的集成基础设施平台，由共享同一引擎、数据存储（本地 SQLite）的三个能力组成：Context 通过 AST 切片、作用域搜索和输出压缩控制 agent 读取的内容；Sextant 实现 OUMV 协议（观察/理解/变更/验证），让 agent 连接运行中的应用并验证修改结果，提供 18 个框架适配器；Review Gatekeeper 按工程风险将 diff 分为 Tier 0/1/2 并只把高风险变更路由给人。以 CLI、MCP 工具、生命周期钩子、本地代理与 GitHub App/GitLab 集成等形式提供，按套餐分级（部分写路径需 Solo 及以上，评审门控需 Team/Enterprise）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AST 感知代码切片，Tree-sitter 覆盖 13 种语言
- OUMV 运行时协议：观察、理解、受控变更与验证，含 18 个认证适配器
- 确定性风险路由器将 diff 分为 Tier 0/1/2，并带哈希链审计记录
- 本地代理层压缩在途工具结果并管理 prompt 缓存前缀

## 适用场景

- 让编码 agent 只读取仓库中相关的代码切片以节省上下文
- 让 agent 连接运行中的 Web/后端应用验证修改是否真的生效
- 团队按风险分级自动分流 AI 生成代码的人工评审
- 对 agent 的编辑做密钥泄露与危险命令的本地拦截

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L7:  TokenSafe is an integrated infrastructure platform for AI coding agents. Context cuts what your agent reads. Sextan
> L45: |**Context**|Give the agent the relevant slice of the repository, search results, logs and history — not the whole 
> L118: |**Risk Router**|Classifies a diff into **Tier 0** (auto-merge eligible), **Tier 1** (fast-track review) or **Tier

## 星数曲线

```mermaid
xychart-beta
    title "tokensafe-dev/tokensafe 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-18", "2026-12-19", "2026-12-26"]
    y-axis "stars" 46 --> 50
    line [48, 47, 48, 49, 49]
```

2026-11-27 48 → 2026-12-26 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ef9440a8dfc3` · [字段定义](../../DATASET.md)*
