# Limbo0x01/osm

⭐ 80 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Limbo0x01/osm) · 个人维护

**面向渗透测试与 CTF 的终端 AI 安全代理**

一个运行在终端里的 AI 代理：给定授权范围内的目标后自主执行侦察、Web 测试与 CTF 解题，实际运行 shell 命令、发 HTTP 请求、读写文件、后台扫描并给子代理分派子任务。每条命令经 bubblewrap 沙箱运行，文件只读、仅工作目录可写、网络默认关闭并有 scope 阻断。flag 只有在命令真实输出中出现才算证明。上下文按 32K 窗口截断旧工具输出以控制 token。支持 87 类漏洞 playbook、从胜利中保存 lesson、MCP 接入 Burp/IDA。仅支持 Linux，需 Go 1.22+ 源码构建。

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

- 每条命令运行在 bubblewrap 沙箱内，scope 外主机被阻断
- flag 以命令真实输出为证（✓ proven / ✗ not）
- 87 类漏洞与 CTF playbook，胜利后可保存 lesson 供后续会话加载
- 兼容任意 OpenAI-compatible API 与本地 llama.cpp/Ollama/LM Studio/vLLM 服务

## 适用场景

- 在 bug bounty 授权范围内让代理自主执行侦察与 Web 测试
- 用 /ctf 命令一次性求解 CTF 题目并输出 JSON 结果
- 用 /writeup 从证据生成漏洞报告或 CTF writeup
- 通过 MCP 接入 Burp、IDA 等已有工具链

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: A security agent for your terminal. Give it a target that's in scope and it does the work itself: recon, web
> L12: sandbox, and it works with any model: Claude, GPT, Gemini, OpenRouter, or one running on your own machine.
> L68: - **Linux.** The sandbox is bubblewrap, which is Linux-only.

## 星数曲线

```mermaid
xychart-beta
    title "Limbo0x01/osm 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 36 --> 84
    line [40, 80]
```

2026-12-21 40 → 2026-12-23 80（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9ea8f435a616` · [字段定义](../../DATASET.md)*
