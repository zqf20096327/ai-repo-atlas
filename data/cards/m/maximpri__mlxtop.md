# maximpri/mlxtop

⭐ 166 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/maximpri/mlxtop) · 个人维护

**本地 LLM 推理性能监控工具：诊断慢因并给出建议**

面向本地推理引擎的终端监控仪表盘：读取 Ollama、LM Studio、llama.cpp、vLLM、MLX 等 17 个引擎的本地 API，在同一屏幕展示内存、换页、GPU 负载与引擎自身的 tokens/s，并用一行文字指出当前瓶颈（如换页、首 token 等待）。提供 Advisor 视图按量化/上下文/KV cache 组合给出适配建议；对不输出运行时指标的引擎提供代理模式统计实时速度。单二进制、无需 sudo，数据留在本机。macOS 需 Apple Silicon，不支持 Intel Mac；Windows 不报换页。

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

- 读取 17 个本地推理引擎的本地 API 并显示运行时指标
- 诊断视角：一行判定瓶颈（内存换页、GPU 占满、首 token 延迟等）
- Advisor 视图枚举可用的量化、上下文窗口与 KV cache 组合
- 代理模式为安静引擎补齐实时速度与请求计数，仅监听回环地址

## 适用场景

- 诊断本地 LLM 为何变慢以及该改什么参数
- 多个 agent 会话共享一个模型时观察排队与首 token 等待
- 确认 prefix caching 是否生效
- 通过 JSON 导出接入脚本与仪表盘

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: The `top` for local inference. It shows memory, paging and the GPU next to
> L7: model back. It reads Ollama, LM Studio, llama.cpp, vLLM, MLX and more: 17
> L161: mlxtop finds a running engine by its process and reads its local API. The

## 星数曲线

```mermaid
xychart-beta
    title "maximpri/mlxtop 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 150 --> 167
    line [151, 152, 153, 155, 156, 157, 159, 160, 162, 163, 164, 165, 166, 166]
```

2026-11-19 151 → 2026-12-18 166（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `93f4bf963c21` · [字段定义](../../DATASET.md)*
