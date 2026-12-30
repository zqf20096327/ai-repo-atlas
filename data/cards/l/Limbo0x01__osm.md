# Limbo0x01/osm

⭐ 157 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Limbo0x01/osm) · 个人维护

**终端里的 AI 漏洞赏金 agent：自动侦察并取证漏洞**

以 Go 编写的开源命令行 agent，面向漏洞赏金、渗透测试与 CTF 场景：读取授权范围内的目标后执行侦察（域名、主机、端口），按 94 个 playbook 爬取并测试，对 IDOR、XSS、SSRF、SQL 注入等漏洞给出真实证据而非仅凭模型判断。每条命令在 bubblewrap 沙箱内运行，网络仅可达 scope 内目标，提供四种执行确认模式。通过 /connect 选择模型 provider（云端 API 或本机模型服务器），支持 Claude Code 经 MCP 引导、最多 4 个辅助 agent 分工与本地离线知识库检索。仅支持 Linux。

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

- 对 IDOR、XSS、SSRF、SQL 注入等漏洞类别做证据自校验
- bubblewrap 沙箱：文件只读、网络限定在 scope 内
- 支持任意模型：Claude/GPT/Gemini/OpenRouter 或本机模型
- 94 个 playbook 与离线知识库检索，可保存经验教训

## 适用场景

- 在赏金项目 scope 内自动化侦察与漏洞验证
- CTF 练习中让 agent 找到并证明 flag
- 本地模型驱动的授权渗透测试流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L31: osm is an open-source bug bounty agent (bugbounty, pentesting and CTF). It runs real commands, reads what comes bac
> L183: - **A model that can call tools**: an API key for a hosted model, or a model server on your machine (see below).

## 星数曲线

```mermaid
xychart-beta
    title "Limbo0x01/osm 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 29 --> 168
    line [40, 80, 96, 109, 117, 138, 149, 157]
```

2026-12-21 40 → 2026-12-30 157（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3175920e4f48` · [字段定义](../../DATASET.md)*
