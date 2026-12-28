# SikamikanikoBG/homelab-monitor

⭐ 257 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/SikamikanikoBG/homelab-monitor) · [官网](https://sikamikanikobg.github.io/homelab-monitor/) · 个人维护

**自托管家庭实验室仪表盘：监控 GPU/容器/电费，AI agent 经审批可执行运维操作**

单容器部署的自托管家庭实验室仪表盘，聚合多台主机（Linux/Pi/Windows，经 SSH）的 GPU 负载与 VRAM、容器、systemd 服务、磁盘、在线状态与电费成本。内置 AI agent：自动发现网络内模型服务器或接入云 API，以自然语言回答并执行白名单运维动作（无 shell，需用户审批），提供定时例程与审计日志。默认关闭，仅经仪表盘登录启用；另提供只读 MCP server 供外部 AI agent 探索数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AI agent，与仪表盘相同工具集读取实验室断面，回答以文本与表格呈现
- 自动发现并测试网络内模型服务器：Ollama、vLLM、llama.cpp、LM Studio、LocalAI
- 固定操作目录+每机策略+双次策略校验+审批制，全程活动可导出 JSON/CSV
- Benchmark Lab 对本地 ollama 模型扫描上下文规模，记录 VRAM 容纳上限与能耗

## 适用场景

- 查看哪张 GPU 在跑哪个模型、各容器/进程耗电与电费
- 通过 Ask 功能用自然语言询问整个实验室断面
- 夜间定时执行磁盘、容器、模型清理等例程并接收审批提案
- Benchmark Lab 实测本地模型在自家显卡上的 tokens/sec 与 VRAM 上限

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L12: **Ask your homelab.** One self-hosted page for every box and GPU you run — and an AI agent that reads all of it, an
> L43: **Your models, your rules.** It finds the model servers already on your network — Ollama, vLLM, llama.cpp, LM Studi

## 星数曲线

```mermaid
xychart-beta
    title "SikamikanikoBG/homelab-monitor 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 238 --> 258
    line [239, 240, 242, 245, 246, 248, 249, 250, 252, 253, 255, 256, 257]
```

2026-11-29 239 → 2026-12-28 257（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c21d9607f252` · [字段定义](../../DATASET.md)*
