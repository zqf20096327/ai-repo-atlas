# Limbo0x01/osm

⭐ 138 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Limbo0x01/osm) · 个人维护

**给授权安全测试者用的终端 AI bug bounty agent**

osm 是运行在终端的 AI bug bounty agent（覆盖 bugbounty、pentesting、CTF）：用户提供 scope 后，它执行侦察、爬取测试，并以真实证据证明 IDOR、XSS、SSRF、SQL 注入等漏洞。每条命令在 bubblewrap 沙箱内运行，文件只读、网络仅限 scope，四种模式控制变更前是否询问。用 Go 1.22+ 编写，声明 0 个 Go 模块依赖，Linux 专用，git clone 后经 setup.sh 构建。支持任意模型提供商（API 或本地模型），Claude Code 可经 MCP 引导它，内置 94 个 playbook 与离线 playbook/CVE 知识库检索。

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

- 沙箱内运行命令：文件只读、网络仅限声明的 scope
- 用真实证据自证 IDOR、XSS、SSRF、SQLi 等漏洞，并附 94 个 playbook
- 支持任意模型：Claude、GPT、Gemini、OpenRouter 或本地模型
- 离线知识库检索 playbook 与 CVE，Claude Code 可经 MCP 引导

## 适用场景

- 在 bug bounty 项目 scope 内做自动化侦察与漏洞挖掘
- CTF 比赛中寻找并证明 flag
- 对自有练习应用做渗透测试训练

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L31: osm is an open-source bug bounty agent (bugbounty, pentesting and CTF). It runs real commands, reads what comes bac
> L5:  Give it a target that's in scope. It does the recon, hunts for bugs and proves them with real evidence.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7579c73efde6` · [字段定义](../../DATASET.md)*
