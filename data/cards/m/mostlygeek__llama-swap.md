# mostlygeek/llama-swap

⭐ 6,578 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/mostlygeek/llama-swap) · [官网](https://llama-swap.ai) · 个人维护

**本地多模型热切换代理：按需启停任意本地 AI 服务器**

Go 编写的单二进制代理，通过一个配置文件管理多个本地推理服务器：请求到达时按需启动对应后端（llama.cpp、vllm、stable-diffusion.cpp、ComfyUI 等），在模型间自动切换并按 ttl 卸载闲置模型。转发 OpenAI、Anthropic、llama-server、SDAPI 等多组端点，提供 Web UI、Playground、日志流、Prometheus 指标、API key 与 profiles/矩阵 DSL 并发控制。面向在本地运行多模型的用户；构建源码需 Go 和 Node.js。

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

- 按需启动/切换/自动卸载多个本地推理服务器
- 转发 OpenAI/Anthropic/llama-server/SDAPI 多组 API 端点
- 单二进制无外部依赖，附带 Web UI、日志流与 Prometheus 指标
- 支持 Docker/Podman、profiles、swap 矩阵 DSL 与参数过滤

## 适用场景

- 在同一台机器上按需调用多个本地模型而无需手动启停服务
- 用统一入口接入 llama.cpp/vllm 等不同后端
- 通过 profiles 和矩阵配置并发运行或自动卸载闲置模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Run multiple generative AI models on your machine and hot-swap between them on demand. llama-swap works with any Ope
> L19: - ✅ On-demand model switching for many local AI servers (llama.cpp + forks, vllm, stable-diffusion.cpp, audio.cpp, 

## 星数曲线

```mermaid
xychart-beta
    title "mostlygeek/llama-swap 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6267 --> 6606
    line [6295, 6303, 6317, 6328, 6338, 6346, 6353, 6360, 6368, 6376, 6388, 6394, 6407, 6423, 6436, 6449, 6459, 6470, 6482, 6498, 6508, 6526, 6533, 6542, 6555, 6569, 6578]
```

2026-11-24 6,295 → 2026-12-23 6,578（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d641827d22f7` · [字段定义](../../DATASET.md)*
