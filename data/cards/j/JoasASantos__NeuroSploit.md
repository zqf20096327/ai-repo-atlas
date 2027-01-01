# JoasASantos/NeuroSploit

⭐ 1,723 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/JoasASantos/NeuroSploit) · [官网](https://neurosploitai.github.io/) · 个人维护

**给安全团队的 Rust 自主渗透测试框架，多模型驱动自动出报告**

以 Rust 引擎为核心编排器的 CLI 渗透测试框架：指向目标后自动完成侦察、利用、链式攻击、验证并生成报告，规划器调度专家 agent 并行执行，每次发现经线上重放确认并由第二模型交叉投票。支持黑盒/白盒/灰盒/主机/移动/容器等 8 种模式，内置 230+ 工具箱、MCP 配置档、C2 会话复用与操作员检查点门控。安装脚本自动补齐 git、Node.js、nmap 等依赖，提供 Web 控制台与 SARIF/PDF 报告输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 编排引擎：侦察→选 agent→并行利用→线上重放→跨模型投票→报告
- 支持 28 个 LLM 提供商，包括 AWS Bedrock 与 ollama/llama.cpp/vllm 本地运行时
- 8 种测试模式与 MCP 配置档（Web/移动/二进制/C2/Kali 80+ 工具）
- 高影响操作默认禁用，由操作员检查点门控并记录审计

## 适用场景

- 对授权目标执行端到端自动化渗透测试并输出报告
- 对源码仓库做白盒 SAST 审查并给出 file:line 证据
- 对 AI 应用做越狱与提示注入测试（OWASP LLM Top 10）
- 红队授权场景下复用 C2 会话与内网横向链路

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L24: **The harness is the pentester, not the model.** A Rust engine runs the methodology: picks specialist agents for wh
> L146: 28 LLM providers supported — API key, local subscription, or AWS Bedrock:
> L95: - **Toolbox (230+ tools):** nmap, rustscan, httpx, nuclei, ffuf, netexec, impacket, bloodhound, trivy, apktool, ghi

## 星数曲线

```mermaid
xychart-beta
    title "JoasASantos/NeuroSploit 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1595 --> 1734
    line [1606, 1609, 1614, 1616, 1625, 1631, 1635, 1640, 1641, 1645, 1644, 1649, 1654, 1659, 1670, 1687, 1690, 1691, 1693, 1695, 1696, 1711, 1714, 1723]
```

2026-12-03 1,606 → 2027-01-01 1,723（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3677a2108d88` · [字段定义](../../DATASET.md)*
