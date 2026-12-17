# Ninnix/q36

⭐ 104 · C · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**面向 Vulkan/Metal 的特定 Qwen 模型本地推理引擎**

QuarkStar 是一个自包含、针对特定模型的本地推理引擎，支持 Qwen3.8-27B、Qwen3.6-35B-A3B 等 5 个指定模型的 GGUF 文件，提供模型专属的 Vulkan 与 Metal 图执行器，附带 CLI 多轮对话、内置工具的编码 Agent、OpenAI/Anthropic 兼容 API 服务器与能力评测工具。构建方式为源码 make（Linux Vulkan / Apple Silicon Metal），不支持 Windows。项目自述处于 alpha 质量阶段，变更快速，模型可能随更优权重出现而被移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Vulkan（Linux）与 Metal（Apple Silicon M1+）两个原生 GPU 后端及 CPU 参考运行时
- q36-server 暴露 OpenAI 兼容 chat/Responses API 与 Anthropic 兼容 Messages API
- q36-agent 内置文件、搜索、shell、进程、web 工具的编码 Agent
- 提供 q36-eval 嵌入式能力回归测试与模型下载校验脚本

## 适用场景

- 在 BC-250 或 Apple Silicon 上本地运行特定 Qwen 模型
- 通过 OpenAI/Anthropic 兼容 API 接入已有客户端或 UI
- 用内置编码 Agent 在本地执行文件与代码修改任务
- 对支持的 GGUF 模型做能力回归评测

## 场景标签

`推理引擎` `编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L8: Q36-specific loading, prompt rendering, tool calls, KV state, HTTP server,
> L256: `q36-server` exposes OpenAI-compatible chat and Responses APIs and an
> L202: `q36-agent` runs inference directly, without a separate HTTP server. It keeps

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/q36 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 82 --> 106
    line [84, 85, 87, 88, 89, 90, 92, 96, 97, 99, 100, 102, 104, 104]
```

2026-11-18 84 → 2026-12-17 104（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7e891d24f737` · [字段定义](../../DATASET.md)*
