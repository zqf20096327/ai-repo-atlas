# tokensafe-dev/tokensafe

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/tokensafe-dev/tokensafe) · [官网](https://tokensafe.dev) · 组织维护

**AI 编码代理的上下文裁剪、运行时验证与代码审查分流基础设施**

面向 AI 编码代理的本地基础设施平台，包含三个共享同一引擎与数据存储的组件：Context 通过 AST 切片、作用域搜索与输出压缩减少代理读取量；Sextant 以 OUMV 协议（观察/理解/变更/验证）连接运行中的应用，覆盖 18 个经认证的前后端框架适配器；Review Gatekeeper 按 Tier 0-2 分级将风险变更路由给人工审查。以 MCP 工具、CLI、hooks 形式接入现有代理。README 标注部分写路径功能仅限 Solo 及以上付费计划。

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

- AST 感知代码切片，Tree-sitter 覆盖 13 种语言，折叠内容可逆恢复
- Sextant/OUMV 运行时验证：观察、变更（OCC 保护）、回滚与沙箱检查，18 个框架适配器
- Review Gatekeeper 确定性风险分级路由，哈希链审计记录
- 密钥与危险编辑确定性拦截，本地代理层压缩在途工具输出

## 适用场景

- 降低 AI 编码代理的上下文与 token 消耗
- 让代理在实际运行的应用上验证修改结果
- 按风险分级自动分流 AI 生成的代码变更，仅人工审查高风险部分
- 阻止代理读取密钥文件或执行危险命令

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  TokenSafe is an integrated infrastructure platform for AI coding agents. Context cuts what your agent reads. Sextan
> L46: |**Context**|Give the agent the relevant slice of the repository, search results, logs and history — not the whole 
> L109: Without a live runtime, `oumv` degrades deliberately: `status` reports `DISCONNECTED`, `observe`/`understand` answ

## 星数曲线

```mermaid
xychart-beta
    title "tokensafe-dev/tokensafe 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-18", "2026-12-19", "2026-12-27"]
    y-axis "stars" 46 --> 50
    line [48, 47, 48, 49, 49]
```

2026-11-28 48 → 2026-12-27 49（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c8c6817e659a` · [字段定义](../../DATASET.md)*
