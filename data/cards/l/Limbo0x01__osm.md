# Limbo0x01/osm

⭐ 187 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Limbo0x01/osm) · 个人维护

**终端里的 AI bug bounty agent：自动侦察并取证漏洞**

Go 编写的开源渗透测试/挖洞 agent：给定范围内目标后执行侦察、爬取、请求测试，对 IDOR、XSS、SSRF、SQL 注入、命令执行等漏洞类别做证据校验后才报告，另含 94 个 playbook 作为线索。命令运行在沙箱内，限制写入与网络访问范围，支持 kill switch 与操作日志。通过 /connect 接入多家模型 API 或本机模型服务；面向 bug bounty、渗透测试与 CTF 参与者。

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

- 自校验证据后判定漏洞，涵盖 IDOR/XSS/SSRF/SQL 注入等类别
- 支持任意模型：Anthropic/OpenAI/OpenRouter/Gemini 等 API 或本机 llama.cpp/Ollama/vLLM
- 沙箱限制写入目录与网络范围，提供 kill switch 与调用日志
- 94 个 playbook 覆盖 JWT、OAuth、请求走私、竞态等场景

## 适用场景

- 在 bug bounty 项目 scope 内自动侦察并寻找漏洞
- CTF 练习中由 agent 定位并证明 flag
- 用本地模型在自己机器上做离线挖洞
- 将验证过的发现输出为 .md/.json/.sarif 报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: osm is an open-source bug bounty agent (bugbounty, pentesting and CTF). It runs real commands, reads what comes bac
> L47: **2. Connect a model**, once: `/connect` in osm. It knows Anthropic, OpenAI, OpenRouter (which has free models), Ge
> L48: finds llama.cpp, Ollama, LM Studio and vLLM on your machine by itself. More on models.

## 星数曲线

```mermaid
xychart-beta
    title "Limbo0x01/osm 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 26 --> 201
    line [40, 80, 96, 109, 117, 138, 149, 157, 179, 187]
```

2026-12-21 40 → 2027-01-01 187（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0b1a6dea14a3` · [字段定义](../../DATASET.md)*
