# mostlygeek/llama-swap

⭐ 6,607 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mostlygeek/llama-swap) · [官网](https://llama-swap.ai) · 个人维护

**本地 AI 服务器的模型热切换代理：按需加载与卸载多个模型**

用 Go 编写的本地推理代理，零外部依赖，单二进制加单配置文件即可运行。通过配置中每个模型对应的启动命令，按需启动、停止 llama.cpp、vllm、ComfyUI 等 OpenAI/Anthropic API 兼容服务器，实现模型间热切换；支持文本、嵌入、语音、图像、视频等端点，提供 Web UI、Prometheus 指标、日志流、API Key、profiles 路由、TTL 自动卸载与 Docker/Podman 运行模型。面向在本地机器运行多个生成式 AI 模型的用户。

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

- OpenAI 与 Anthropic API 兼容端点，覆盖文本/嵌入/语音/图像/视频
- 按需模型热切换，支持 llama.cpp、vllm、stable-diffusion.cpp、ComfyUI 等
- 单二进制零依赖部署，提供 Web UI、Playground 与 Prometheus 指标
- TTL 自动卸载、swap matrix 并发运行、API Key 访问控制

## 适用场景

- 在本机按需切换运行多个大模型，节省显存
- 为多个不同后端推理服务器提供统一的 OpenAI 风格 API
- 通过 Web UI 和指标监控本地模型的请求与运行状态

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
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6301 --> 6634
    line [6328, 6338, 6346, 6353, 6360, 6368, 6376, 6388, 6394, 6407, 6423, 6436, 6449, 6459, 6470, 6482, 6498, 6508, 6526, 6533, 6542, 6555, 6569, 6578, 6588, 6595, 6607]
```

2026-11-27 6,328 → 2026-12-26 6,607（+279）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9d9d2d938c45` · [字段定义](../../DATASET.md)*
