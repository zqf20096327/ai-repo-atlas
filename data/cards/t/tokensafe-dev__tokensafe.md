# tokensafe-dev/tokensafe

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/tokensafe-dev/tokensafe) · [官网](https://tokensafe.dev) · 组织维护

**给 AI coding agent 提供上下文裁剪、运行时验证与风险审查的基础设施平台**

面向使用 AI coding agent 的开发团队：Context 组件通过 AST 切片、范围检索与命令压缩减少 agent 读取的内容；Sextant 通过 OUMV 协议（Observe/Understand/Mutate/Verify）连接运行中的应用，支持 18 个适配器覆盖 React/Next.js/FastAPI/Flask/Django/Gin/Express 等技术栈，agent 可观察状态并验证改动结果；Review Gatekeeper 按 Tier 0/1/2 对 diff 做确定性风险分级，仅将高风险变更路由给人工，支持 GitHub App 与 GitLab 路径。三者共享本地引擎与 SQLite 存储，一次安装。无运行时时 verify 返回 OFFLINE_STATIC_VERIFY 标记的静态子集；写入路径需 Solo 及以上套餐。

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

- AST 切片、BM25 检索与命令压缩减少 agent 上下文占用
- OUMV 运行时验证：观察、理解、受控修改、验证运行中应用
- Review Gatekeeper 按风险分级路由 diff，Tier 0 可自动合并
- 18 个认证适配器覆盖 React/Next.js/FastAPI/Django/Gin/Express 等技术栈

## 适用场景

- 让 coding agent 只读仓库中相关的代码片段以节省上下文
- agent 修改代码后在运行中的应用上验证改动是否生效
- 对 AI 生成的大量 diff 按风险分级，只让人工审查高风险变更

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  TokenSafe is an integrated infrastructure platform for AI coding agents. Context cuts what your agent reads. Sextan
> L16:  Trial
> L23:  Pricing &bull;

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `d9eafa316a92` · [字段定义](../../DATASET.md)*
