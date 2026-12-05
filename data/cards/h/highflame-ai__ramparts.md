# highflame-ai/ramparts

⭐ 101 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/highflame-ai/ramparts) · [官网](https://www.highflame.com) · 组织维护

**MCP 服务器与 AI agent skill 的安全扫描器**

用 Rust 编写的安全扫描工具，扫描 AI agent 信任的两类接口：网络上的 MCP 服务器与磁盘加载的 skill 文件。检测器覆盖提示注入、工具投毒、密钥泄露、路径穿越、命令注入，经 OSV.dev 查供应链 CVE，用内容指纹做 rug-pull 漂移检测，并做绕过规避的归一化重扫（零宽字符、同形字、编码）。结果映射到 OWASP MCP Top 10 与 Agentic Skills Top 10 标签，输出终端/JSON/SARIF/markdown 报告，可作 REST 服务或 stdio MCP 服务器运行。README 提示其分析静态元数据，建议配合运行时防护使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 52 条 YARA 预扫规则加归一化/解码重扫，抗零宽字符与同形字规避
- LLM 辅助分析静态规则难以覆盖的语义问题（工具描述与行为不符等）
- 内容指纹基线检测 MCP 配置、工具定义与 skill 文件的批准后变更
- SARIF 2.1.0 输出可接入 GitHub Advanced Security / GitLab / Azure DevOps

## 适用场景

- 接入第三方 MCP 服务器前做安全审计
- 发布 agentskills.io bundle 前按规范校验并检查过宽的工具授权
- 在 CI/CD 中门禁拦截新增 skill 或修改 MCP 配置的 PR
- 输出 OWASP 标签证据以满足 AI agent 部署安全合规要求

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: # Ramparts: security scanner for MCP servers and AI agent skills
> L17: **Ramparts** scans the two surfaces an AI agent trusts most: the **MCP servers** it talks to over the network, and 
> L50: - **MCP users** — scan third-party MCP servers before connecting; validate local servers before production

## 星数曲线

```mermaid
xychart-beta
    title "highflame-ai/ramparts 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 97 --> 102
    line [98, 99, 100, 101, 100, 101, 101]
```

2026-11-02 98 → 2026-12-05 101（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `7d0d184fef0e` · [字段定义](../../DATASET.md)*
