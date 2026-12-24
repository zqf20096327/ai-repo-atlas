# Limbo0x01/osm

⭐ 96 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Limbo0x01/osm) · 个人维护

**给漏洞赏金/渗透测试/CTF 用户的终端 AI 代理**

纯 Go 编写的终端 AI 安全代理：用户给定授权范围内的目标，代理自主运行 shell 命令、发 HTTP 请求、读写文件、后台跑扫描并读取结果继续推进。每条命令在 bubblewrap 沙箱内运行，越界主机请求被防火墙拦截；flag 只有在命令真实输出中出现才算证明。内置 87 类漏洞 playbook，可从成功经验保存 lesson 供后续运行加载。支持 API 模型与本地模型（llama.cpp/Ollama/LM Studio/vLLM），通过 MCP 接入 Burp、IDA 等工具。仅支持 Linux，需 Go 1.22+ 构建安装。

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

- 每条命令经 bubblewrap 沙箱运行，作用域外主机被拦截
- flag 仅当命令真实输出包含时才判定为 proven
- 内置 87 类漏洞/CTF playbook，可从成功运行保存 lessons
- 通过 MCP 接入 Burp、IDA 等外部工具

## 适用场景

- 在漏洞赏金项目授权范围内自动做侦察与 Web 测试
- 打 CTF 时让代理自动找并证明 flag
- 用两个测试账号验证 IDOR 等访问控制漏洞

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: A security agent for your terminal. Give it a target that's in scope and it does the work itself: recon, web
> L35: - **Proof, not claims.** A flag counts only when a command's real output contains it: ✓ proven, ✗ not.
> L97: - **Linux.** The sandbox is bubblewrap, which is Linux-only.

## 星数曲线

```mermaid
xychart-beta
    title "Limbo0x01/osm 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 35 --> 101
    line [40, 80, 96]
```

2026-12-21 40 → 2026-12-24 96（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c1dbd62aef67` · [字段定义](../../DATASET.md)*
