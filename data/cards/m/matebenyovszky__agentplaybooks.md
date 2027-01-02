# matebenyovszky/agentplaybooks

⭐ 13 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/matebenyovszky/agentplaybooks) · [官网](https://agentplaybooks.ai/) · 个人维护

**AI agent 的便携化配置管理平台：跨平台同步技能与凭据**

将 AI agent 的人设、技能（SKILL.md）、MCP 服务器、项目指令、记忆与凭据存入单个可移植的 playbook，作为跨平台的唯一事实来源。通过 CLI（doctor/sync/push/pull）将 playbook 同步到 Claude、Cursor、ChatGPT/Codex 等宿主，支持导出为 Agent Plugin、MCP、OpenAPI、Markdown 等格式。内置 AES-256-GCM 密钥保险库（服务端注入、强制过期、主机白名单）、审计链（SHA-256 哈希链、JSONL/CSV 导出）与团队角色访问控制。基于 Next.js + Supabase，可自托管，部署目标为 Cloudflare Workers。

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

- 单一 playbook 跨 Claude/ChatGPT/Cursor/Gemini 等平台同步，避免厂商锁定
- AES-256-GCM 密钥保险库：agent 仅按名引用，值不进入上下文
- CLI doctor 审计本地 agent 配置，sync 生成各平台目标文件
- 审计支持 SHA-256 哈希链、SIEM webhook 转发与可验证导出

## 适用场景

- 在多个 AI 编辑器/客户端间保持 agent 配置一致
- 自托管管理团队 agent 凭据与审计记录
- 将技能与 MCP 配置打包发布为可安装的插件

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **One playbook, every agent.** A portable operating environment for AI agents — persona, skills, MCP servers, projec
> L5: Keep your agents yours. AgentPlaybooks stores skills, personas, MCP servers, project instructions, and memory in one
> L50: - CLI + portable Agent Plugin: audit your local agent config, then sync one playbook

## 星数曲线

```mermaid
xychart-beta
    title "matebenyovszky/agentplaybooks 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 13, 13]
```

2026-12-04 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ef8099cc838f` · [字段定义](../../DATASET.md)*
