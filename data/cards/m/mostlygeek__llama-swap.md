# mostlygeek/llama-swap

⭐ 6,533 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/mostlygeek/llama-swap) · [官网](https://llama-swap.ai) · 个人维护

**本地多 AI 服务器按需热切换的代理层**

以单个 Go 编译的二进制加一份配置文件运行，作为代理在多个本地推理服务器之间按需启动、切换和卸载模型。透明代理 OpenAI API（completions/chat/embeddings/audio/images/realtime）、Anthropic API（messages）、llama-server 扩展端点及 SDAPI 图像端点，请求到达时自动拉起对应模型进程，支持 ttl 自动卸载、profiles 运行时切换路由、并发模型 swap matrix、API key 访问控制、Prometheus metrics、远程日志流和内置 Web UI（含 Playground）。零外部依赖，支持 Docker/Podman 容器化推理后端。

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

- 单一二进制 + 单一配置文件，零外部依赖
- 按需热切换多推理服务器，支持 ttl 自动卸载与并发 swap matrix
- 代理 OpenAI/Anthropic API 及 llama-server、SDAPI、audio.cpp、ComfyUI 端点
- Web UI（/ui）含 Playground、请求指标与日志实时流

## 适用场景

- 在单机上运行多个大模型并按需自动切换加载
- 统一 OpenAI 兼容接口访问 llama.cpp/vllm 等多种本地推理后端
- 通过 profiles 按场景切换模型路由并设置自动卸载策略
- 用 Prometheus 指标和日志流监控本地推理服务运行状态

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L8: Run multiple generative AI models on your machine and hot-swap between them on demand. llama-swap works with any Ope
> L19: - ✅ On-demand model switching for many local AI servers (llama.cpp + forks, vllm, stable-diffusion.cpp, audio.cpp, 

## 星数曲线

```mermaid
xychart-beta
    title "mostlygeek/llama-swap 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 6244 --> 6551
    line [6269, 6272, 6281, 6287, 6295, 6303, 6317, 6328, 6338, 6346, 6353, 6360, 6368, 6376, 6388, 6394, 6407, 6423, 6436, 6449, 6459, 6470, 6482, 6498, 6508, 6526]
```

2026-11-19 6,269 → 2026-12-18 6,526（+257）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `feb2b001ce3d` · [字段定义](../../DATASET.md)*
