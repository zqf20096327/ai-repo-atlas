# 0x0pointer/Agent-smith

⭐ 161 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/0x0pointer/Agent-smith) · [官网](https://discord.gg/Pg6gBbr2Vj) · 个人维护

**授权渗透测试的 AI agent 框架：50+ 工具由 LLM 编排执行**

基于 MCP 客户端（Claude Code/Codex/OpenCode 等）运行的渗透测试框架，提供 35+ 技能作为方法论文本而非脚本，由 LLM 生成针对性攻击；覆盖侦察、web 利用、白盒 ASVS 审查、AI 红队、威胁建模与修复补丁等场景。所有扫描器在临时 Docker 容器内运行，带成本/时间限制、QA 后台守护、带外盲注确认与证据裁决门，并提供 localhost:7777 协作仪表盘。明确声明仅限授权测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能链式组合：/pentester 可自动转向 /web-exploit、/codebase、/ai-redteam 等技能
- BYO LLM：支持 Claude Code、Codex、OpenCode 及任意 MCP 客户端，可全本地运行
- 每次扫描均在临时 Docker 容器内沙箱执行，并限制成本/时间/调用次数
- 产出物覆盖发现报告、Burp-ready PoC、威胁模型、补丁与 CVE 提交包

## 适用场景

- 对自有或获书面授权的系统做自动化渗透测试
- 对代码库做 OWASP ASVS 5.0 白盒审查
- 对自己的 LLM 应用做 OWASP LLM Top 10 与提示注入红队测试
- CI/CD 流水线或周期性红队演练中端到端出报告

## 场景标签

`Agent 框架` `网络安全` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The pentest framework built for the tester who wants to think, not babysit.**
> L18: - 🛠 **Bring your own LLM.** Claude Code, OpenAI Codex, OpenCode (any provider — OpenAI, Gemini, Ollama, OpenRouter,

## 星数曲线

```mermaid
xychart-beta
    title "0x0pointer/Agent-smith 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 158 --> 162
    line [159, 160, 161, 161]
```

2026-11-29 159 → 2026-12-05 161（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b1ed359071a3` · [字段定义](../../DATASET.md)*
