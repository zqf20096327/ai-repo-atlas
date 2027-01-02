# Limbo0x01/osm

⭐ 187 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Limbo0x01/osm) · 个人维护

**终端里的 AI bug bounty 代理：自动侦察、找洞并给出实证**

osm 是运行在终端的开源漏洞赏金代理（bugbounty、pentesting、CTF），Go 编写、零 Go 模块依赖。用户给定范围内目标后，它执行真实命令做侦察、抓取请求并测试漏洞，对 IDOR、XSS、SSRF、SQL 注入、命令执行等类型自行验证证据而非仅由模型判断；另含 94 个 playbook、离线 CVE 搜索与 50+ CTF 工具调用。命令在沙箱内运行，默认只触达 scope，支持 yolo/auto/ask 模式、kill switch 与全量调用日志。报告可导出为 .md/.json/.sarif，浏览器端 /graph 可视化攻击面图谱并审批代理请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 IDOR/XSS/SSRF/SQLi/命令执行等漏洞用真实证据自证，不止依赖模型判断
- 支持 Anthropic/OpenAI/OpenRouter/Gemini/DeepSeek 等 API 与本地 llama.cpp/Ollama/LM Studio/vLLM 模型服务器
- 沙箱限制写入范围与网络访问，带 kill switch 与运行记录
- 94 个 playbook 与 50+ CTF 工具，结果可导出 .md/.json/.sarif

## 适用场景

- 在授权的 bug bounty 范围内做自动化侦察与漏洞验证
- CTF 练习中按类别安装工具并自动找 flag
- 接入 Burp Suite 项目文件做攻击面图谱与导出报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L37: osm is an open-source bug bounty agent (bugbounty, pentesting and CTF). It runs real commands, reads what comes bac
> L43: ## Setup
> L87: The model doesn't decide what counts as a bug. osm checks the evidence itself:

## 星数曲线

```mermaid
xychart-beta
    title "Limbo0x01/osm 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 26 --> 201
    line [40, 80, 96, 109, 117, 138, 149, 157, 179, 187, 187]
```

2026-12-21 40 → 2027-01-02 187（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `630d3e8ac597` · [字段定义](../../DATASET.md)*
