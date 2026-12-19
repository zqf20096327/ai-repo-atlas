# mostlygeek/llama-swap

⭐ 6,542 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/mostlygeek/llama-swap) · [官网](https://llama-swap.ai) · 个人维护

**本地 AI 服务器的模型按需热切换代理：一个二进制管理多模型运行**

用 Go 编写的代理层，运行在本地推理服务器之前，按请求自动启动、切换和卸载模型；单二进制加单个 config.yaml 即可部署，无外部依赖。支持 OpenAI 与 Anthropic API 端点、llama-server 扩展端点、SDAPI 与 ComfyUI，提供 Web UI、Profile 路由、swap matrix 并发矩阵、TTL 自动卸载、日志流、Prometheus 指标与 API key 访问控制。安装途径覆盖 Docker、Homebrew、MacPorts、WinGet、预编译二进制与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按需自动启停本地推理服务器，支持 TTL 自动卸载与并发 swap matrix DSL
- 代理 OpenAI/Anthropic/llama-server/SDAPI/ComfyUI 端点
- Web UI 含 Playground、请求指标与日志实时流
- 单二进制零外部依赖，Docker/Podman、Kubernetes 环境变量配置支持

## 适用场景

- 在本机按需运行多个本地模型并自动切换
- 为多个推理后端提供统一的 OpenAI API 入口
- 限制访问并监控本地推理服务的日志与 GPU 指标

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Run multiple generative AI models on your machine and hot-swap between them on demand. llama-swap works with any Ope
> L19: - ✅ On-demand model switching for many local AI servers (llama.cpp + forks, vllm, stable-diffusion.cpp, audio.cpp, 
> L50: - ✅ llama-swap API

## 星数曲线

```mermaid
xychart-beta
    title "mostlygeek/llama-swap 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 6246 --> 6559
    line [6272, 6281, 6287, 6295, 6303, 6317, 6328, 6338, 6346, 6353, 6360, 6368, 6376, 6388, 6394, 6407, 6423, 6436, 6449, 6459, 6470, 6482, 6498, 6508, 6526, 6533]
```

2026-11-20 6,272 → 2026-12-19 6,533（+261）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ded1ecd7fd0e` · [字段定义](../../DATASET.md)*
