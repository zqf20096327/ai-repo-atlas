# mostlygeek/llama-swap

⭐ 6,595 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mostlygeek/llama-swap) · [官网](https://llama-swap.ai) · 个人维护

**本地 AI 服务器按需热切换与多模型调度代理**

以 Go 编写的本地模型代理层，用户通过一个二进制与一份配置文件声明多个推理服务器（llama.cpp、vllm、stable-diffusion.cpp、audio.cpp、ComfyUI 等），请求到达时自动启动/卸载对应模型实现按需热切换。提供 OpenAI/Anthropic 兼容端点、Web UI、日志流、Prometheus 指标、API key、TTL 自动卸载与并发模型矩阵。安装途径覆盖 Docker、Homebrew、MacPorts、WinGet、发布二进制与源码编译（需 Go 与 Node.js）。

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

- 按需启动/卸载本地推理服务器实现模型热切换，支持自定义 swap 矩阵并发运行多模型
- OpenAI、Anthropic、llama-server、SDAPI 等多套 API 端点转发
- Web UI 含 Playground、请求指标与捕获，远程日志流与 /metrics Prometheus 端点
- TTL 自动卸载、hooks 预加载、stripParams/setParams 请求过滤

## 适用场景

- 在本机按需运行多个 LLM 并自动切换
- 为 ComfyUI/语音/图像生成服务器提供统一代理入口
- 远程监控各模型的运行日志与 GPU 指标

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Run multiple generative AI models on your machine and hot-swap between them on demand. llama-swap works with any Ope
> L19: - ✅ On-demand model switching for many local AI servers (llama.cpp + forks, vllm, stable-diffusion.cpp, audio.cpp, 
> L53: - ✅ llama-swap API

## 星数曲线

```mermaid
xychart-beta
    title "mostlygeek/llama-swap 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6290 --> 6622
    line [6317, 6328, 6338, 6346, 6353, 6360, 6368, 6376, 6388, 6394, 6407, 6423, 6436, 6449, 6459, 6470, 6482, 6498, 6508, 6526, 6533, 6542, 6555, 6569, 6578, 6588, 6595]
```

2026-11-26 6,317 → 2026-12-25 6,595（+278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4fd371ac8094` · [字段定义](../../DATASET.md)*
