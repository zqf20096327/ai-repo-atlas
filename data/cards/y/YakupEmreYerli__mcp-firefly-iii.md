# YakupEmreYerli/mcp-firefly-iii

⭐ 12 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/YakupEmreYerli/mcp-firefly-iii) · [官网](https://yakupemreyerli.github.io/mcp-firefly-iii/) · 个人维护 · 中文 README

**让 AI 助手安全操作自托管 Firefly III 记账数据的 MCP 服务器与 CLI**

面向 Firefly III 个人记账实例的 MCP 服务器与命令行工具：将 152 个 Firefly III 操作封装为 5 个按读写/删除分域的 MCP 工具或 firefly-cli 命令。安全机制包括每次写入默认 dry_run 预览、批量更新强制 max_matches 校验、读写删除三域分离授权；支持 stdio 与 HTTP 两种传输，内嵌 OAuth 2.1 授权服务器供不支持静态令牌的客户端使用，通过每日版本自检提示更新。需自备 Firefly III 实例与 Personal Access Token，无托管后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 152 个操作封装为 5 个分域元工具，减少模型工具列表膨胀
- 所有写入默认 dry_run 预览，删除与批量改写需额外 --destructive 标志
- 内嵌 OAuth 2.1 授权服务器，支持 Claude web/移动端与 ChatGPT 直连
- 同一包附带 firefly-cli 命令行，供可执行 shell 的 agent 与脚本使用

## 适用场景

- 用自然语言让 Claude 查询月度支出、归类交易、整理订阅账单
- 批量给未分类交易建议并写入类别，写入前逐条预览确认
- 通过 n8n 等自动化工具以静态令牌接入 HTTP 端点
- 让 Claude web 或手机端直接连接家庭服务器上的记账数据

## 场景标签

 · 领域:个人理财/AI 工具接入

## 证据(README 行号)

> L5: An MCP server and a command-line tool that give an AI assistant access to your own Firefly III instance — 152 operat
> L9: Firefly III MCP: a security-first, self-hosted MCP server for Firefly III, with 152 operations behind 5 scoped tools
> L31: - **Read/write/destructive are separately scoped and enforced**, not just annotated — over stdio by the Firefly tok

## 星数曲线

```mermaid
xychart-beta
    title "YakupEmreYerli/mcp-firefly-iii 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-16 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `92d0c631c00d` · [字段定义](../../DATASET.md)*
