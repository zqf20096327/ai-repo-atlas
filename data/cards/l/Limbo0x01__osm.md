# Limbo0x01/osm

⭐ 117 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Limbo0x01/osm) · 个人维护

**终端里的开源漏洞赏金 AI agent：做侦察并取证证明漏洞**

Go 编写的终端 AI agent，面向 bug bounty、渗透测试与 CTF 场景：对授权目标执行侦察（子域、主机、端口），按 94 个 playbook 测试漏洞，并用真实证据验证 IDOR、越权、XSS、SSRF/XXE 与 CTF flag；非 playbook 覆盖的问题仅作为线索报告。所有命令在 bubblewrap 沙箱内运行，网络仅达 scope 内目标，提供四种执行审批模式、最多 4 个并行 helper agent，并可通过 MCP 接入 Burp/IDA 等工具。依赖 Linux 沙箱与支持 tool calling 的模型，上下文按 32K 窗口裁剪以控制 token 消耗。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IDOR/XSS/SSRF 等漏洞用真实证据自动验证，非模型自行判定
- bubblewrap 沙箱限制写入目录与网络范围，四种审批模式
- 94 个漏洞 playbook，最多 4 个并行 helper agent
- 支持本地模型（llama.cpp/Ollama/LM Studio/vLLM 端口自动发现）

## 适用场景

- 在 bug bounty 项目授权范围内做自动化侦察与漏洞取证
- CTF 练习中让 agent 寻找并证明 flag
- 用本地模型在练习靶场复现越权类漏洞
- 通过基准脚本测试 agent 在已知漏洞应用上的表现

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L30: osm is an open-source bug bounty agent (bugbounty, pentesting and CTF). It runs real commands, reads what comes bac
> L5:  Give it a target that's in scope. It does the recon, hunts for bugs and proves them with real evidence.
> L78: It looks for other bugs too, with **94 playbooks** (SQLi, SSTI, JWT, OAuth, request smuggling, race conditions, pwn

## 星数曲线

```mermaid
xychart-beta
    title "Limbo0x01/osm 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 33 --> 124
    line [40, 80, 96, 109, 117]
```

2026-12-21 40 → 2026-12-26 117（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `67cb3a5afac3` · [字段定义](../../DATASET.md)*
