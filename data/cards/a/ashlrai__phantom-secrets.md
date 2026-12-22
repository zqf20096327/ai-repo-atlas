# ashlrai/phantom-secrets

⭐ 20 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ashlrai/phantom-secrets) · [官网](https://phm.dev/secrets) · 个人维护

**给 AI 编码代理的本地密钥保险库：.env 换占位符，代理按路由注入**

Phantom Secrets 将托管 .env 中的真实密钥移入本地保险库（OS 凭据存储或加密文件），原处留下 phm_ 占位符；在 127.0.0.1 启动本地代理，仅对匹配路由的 auth header 注入保险库值，MCP 工具只返回名称与状态等无值元数据。面向使用 AI 编码代理（Claude Code、Cursor、Windsurf、Codex、Gemini CLI）的开发者，提供 phantom CLI 与 MCP server 两种形态。README 明确边界：不覆盖非托管文件、同用户其他进程、持有活动代理 bearer 的进程；本地使用无需 Phantom Cloud。安装为下载 release 归档并校验 sha256。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- phantom init 将 .env 值移入本地保险库并替换为 phm_ 占位符
- 本地回环代理仅向匹配路由的 auth header 注入密钥，客户端 header/body 不解析占位符
- 为 5 种 AI 客户端提供 MCP 配置生成命令，MCP 响应不返回真实密钥值
- phantom check --log 扫描代理转录/日志并报告泄露位置，不打印密钥

## 适用场景

- 使用 AI 编码代理时防止 .env 中的 API key 进入转录或工具调用
- 为团队仓库生成无值 JSON 状态用于脚本与合规检查
- 在本地开发流程中按路由隔离地向不同服务注入凭据

## 场景标签

 · 领域:开发者工具/安全

## 证据(README 行号)

> L5: Phantom Secrets replaces managed secrets in `.env` with `phm_` placeholders. Agents and apps read those placeholders
> L95: - Claude Code, Cursor, Windsurf, Codex, and Gemini CLI each have a setup command.

## 星数曲线

```mermaid
xychart-beta
    title "ashlrai/phantom-secrets 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-10", "2026-12-22"]
    y-axis "stars" 19 --> 22
    line [20, 21, 20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `1b1c457193be` · [字段定义](../../DATASET.md)*
