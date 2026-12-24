# Limbo0x01/osm

⭐ 109 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Limbo0x01/osm) · 个人维护

**面向赏金猎人/渗透测试者的终端 AI 安全代理**

运行于终端的自主安全代理：给它授权范围内的目标，它自己执行侦察、Web 测试与 CTF 任务，运行真实 shell 命令、HTTP 请求并读写文件。每条命令在 bubblewrap 沙箱中运行（文件只读、限定写入目录、网络仅限 scope 内主机），按四档权限模式控制执行，flag 只有在命令真实输出中出现才算证明。支持 87 类漏洞 playbook、从成功战果中沉淀 lesson、通过 MCP 接入 Burp/IDA 等工具，并可搭配任意云端或本地模型。仅支持 Linux，需 Go 1.22+ 构建安装。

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

- 每条命令经 bubblewrap 沙箱执行，scope 外主机在运行前被拦截
- 支持任意模型：Claude/GPT/Gemini/OpenRouter 或本地 llama.cpp/Ollama/vLLM
- flag 证明机制：只在命令真实输出包含 flag 时计为 proven
- 内置 87 类漏洞 playbook，并从已证明的战果中学习 lesson

## 适用场景

- 在授权的 bug bounty 范围内自动执行侦察与漏洞测试
- CTF 练习中让代理自主寻找并证明 flag
- 搭配本地模型离线跑安全任务
- 生成基于证据的漏洞报告（/report、/writeup）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: A security agent for your terminal. Give it a target that's in scope and it does the work itself: recon, web
> L12: sandbox, and it works with any model: Claude, GPT, Gemini, OpenRouter, or one running on your own machine.
> L104: - **A model that can call tools**: an API key for a hosted model, or a model server on your machine (see below).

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a64ce6d7ae48` · [字段定义](../../DATASET.md)*
