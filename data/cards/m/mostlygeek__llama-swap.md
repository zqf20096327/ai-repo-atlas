# mostlygeek/llama-swap

⭐ 6,588 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mostlygeek/llama-swap) · [官网](https://llama-swap.ai) · 个人维护

**本地多模型按需热切换代理：为本地 AI 服务器管理模型交换**

用 Go 编写的本地推理服务器代理：按请求按需启动、切换和卸载多个本地 AI 服务器（llama.cpp、vllm、stable-diffusion.cpp、ComfyUI 等），对外提供 OpenAI/Anthropic 兼容端点及 Web UI。单二进制加单配置文件即可运行，无外部依赖；支持 Docker/Podman、API Key、TTL 自动卸载、profiles 路由、并发模型交换矩阵、日志流与 Prometheus 指标。提供 Homebrew/MacPorts/WinGet/预编译二进制/源码等多种安装方式。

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

- 按需热切换本地 AI 服务器，TTL 自动卸载与 hooks 预加载
- OpenAI、Anthropic、llama-server、SDAPI 等多类 API 端点代理
- 提供 Web UI、Playground、请求指标与日志流监控
- profiles 与 swap matrix DSL 支持运行时路由与并发模型

## 适用场景

- 单机 GPU 上按需运行多个本地大模型并自动切换
- 为本地推理服务器提供 OpenAI/Anthropic 兼容 API 网关
- 用 profiles 在不同模型组合间切换工作配置

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Run multiple generative AI models on your machine and hot-swap between them on demand. llama-swap works with any Ope
> L10: Built in Go for performance and simplicity, llama-swap has zero dependencies and is incredibly easy to set up. Get 
> L19: - ✅ On-demand model switching for many local AI servers (llama.cpp + forks, vllm, stable-diffusion.cpp, audio.cpp, 

## 星数曲线

```mermaid
xychart-beta
    title "mostlygeek/llama-swap 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6275 --> 6616
    line [6303, 6317, 6328, 6338, 6346, 6353, 6360, 6368, 6376, 6388, 6394, 6407, 6423, 6436, 6449, 6459, 6470, 6482, 6498, 6508, 6526, 6533, 6542, 6555, 6569, 6578, 6588]
```

2026-11-25 6,303 → 2026-12-24 6,588（+285）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1de0aaf72887` · [字段定义](../../DATASET.md)*
