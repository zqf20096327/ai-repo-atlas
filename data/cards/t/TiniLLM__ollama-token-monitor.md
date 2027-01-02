# TiniLLM/ollama-token-monitor

⭐ 11 · Python · MIT · 推送 2026-07-04 · [GitHub](https://github.com/TiniLLM/ollama-token-monitor) · 个人维护

**本地 Ollama 终端仪表盘：实时统计 token/s、CPU、GPU 与显存**

一个 htop 风格的终端仪表盘，面向在本地运行 Ollama 的用户：通过 11435 端口的透明代理转发流量并逐 token 计数，与 Ollama 的 eval_count 对账；同时用 psutil 展示 Ollama 进程的 CPU/线程/内存，用 ioreg 读取 Apple Silicon GPU 利用率与显存，并通过 /api/ps 显示已加载模型的显存占用与 keep-alive 倒计时。单文件 Python 脚本，依赖 rich/psutil/aiohttp，首次运行自动建虚拟环境；GPU 面板仅限 Apple Silicon，Linux/Intel Mac 上 GPU 面板为空。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 透明代理（:11435）逐流计数 token，完成后与 eval_count/usage 对账
- 读取 ioreg 展示 Apple Silicon GPU 利用率与显存，无需 sudo
- 显示已加载模型的显存、GPU/CPU 分配与 keep-alive 倒计时
- 支持 NDJSON、OpenAI 兼容 SSE 与非流式响应计数

## 适用场景

- 本地跑 Ollama 时观察生成速度与 GPU 占用
- 排查客户端为何没有走代理导致 token 未计数
- 查看已加载模型占用的显存与上下文长度

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **otop** is an htop-style terminal dashboard for Ollama that shows
> L47: Ollama's API doesn't expose other clients' in-flight generations, so otop runs a
> L113: ## Requirements & compatibility

## 星数曲线

```mermaid
xychart-beta
    title "TiniLLM/ollama-token-monitor 星数(近 3 点)"
    x-axis ["2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-25 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `584b939c89ed` · [字段定义](../../DATASET.md)*
