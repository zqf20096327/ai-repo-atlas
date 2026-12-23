# gethuman-sh/human

⭐ 68 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/gethuman-sh/human) · [官网](https://gethuman.sh) · 组织维护

**AI 开发工作台 CLI：把需求到代码审查整成一条安全流水线**

以 Go 编写的开源 CLI 与守护进程，将问题跟踪器、文档、设计、分析与安全沙箱整合为一套安装：通过 devcontainer 运行隔离的 AI 开发代理，配套出站防火墙、密钥遮蔽文件系统、凭据保管与审计日志；提供跨源全文索引、代码导航索引、生命周期技能（ideate 到 review）与策略规则治理。面向使用 Claude Code 的开发团队，支持 Homebrew、curl 脚本、Go install 与 devcontainer Feature 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 守护进程/客户端模式：宿主持凭据、容器内代理转发命令
- 出站 HTTPS 代理按域名过滤（allowlist/blocklist），无需解密流量
- 生命周期技能覆盖 ideate→sprint→plan→execute→review
- 审计与破坏性操作日志持久化且守护进程不删除

## 适用场景

- 在隔离沙箱中让 AI 代理处理 issue 并提交 PR
- 将 Jira/Linear/Notion/Figma/Amplitude 数据统一供给编码代理
- 按团队策略控制代理操作并保留完整审计记录

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: **human is your team's AI dev rig** — everything your AI development needs, best of breed, already wired. Trackers,
> L115: - AI Developer Agents — run Claude Code in isolated containers
> L166: AI agents running inside devcontainers need access to issue trackers, Notion, Figma, and Amplitude, but credential

## 星数曲线

```mermaid
xychart-beta
    title "gethuman-sh/human 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-11-24 68 → 2026-12-23 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7d5fa340d447` · [字段定义](../../DATASET.md)*
