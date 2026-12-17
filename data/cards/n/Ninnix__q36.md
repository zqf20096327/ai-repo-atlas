# Ninnix/q36

⭐ 104 · C · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**本地推理引擎：在 Vulkan/Metal 设备运行特定 Qwen 模型**

QuarkStar 是一个自包含、模型专用的本地推理引擎，主要面向 Qwen4-35B-A3B，也运行 Qwen3.8-27B、Qwen3.6-35B-A3B 与 Inkling Mini 2，使用项目自带的 GGUF 权重。提供 Vulkan（Linux，主要在 AMD BC-250 上调优）与 Metal（Apple Silicon M1+）两条原生图执行路径，以及 CPU 参考运行时。随附交互式 CLI、内置文件/搜索/shell/网络工具的原生 coding agent、兼容 OpenAI/Anthropic API 的 HTTP 服务器与能力回归测试器，支持 SSD 流式加载、MTP 投机解码与视觉输入（仅 Vulkan）。需从源码构建，Windows 暂非构建目标，作者声明处于 alpha 质量阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型专用 Vulkan/Metal 图执行器，CPU 作为参考运行时
- 原生 coding agent 内置文件、搜索、shell、进程、网络工具，支持会话保存与恢复
- 服务器暴露 OpenAI 兼容与 Anthropic 兼容 API，支持流式与磁盘 KV 检查点
- 支持 SSD 流式加载、MTP 投机解码与 --vision 图像输入

## 适用场景

- 在 150 美元的 BC-250 或 16GB Mac 上本地运行 35B 级模型
- 本地运行自带 coding agent 检查测试并修复失败
- 通过兼容 API 的本地服务器接入既有客户端或 UI

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **QuarkStar** is a small native inference engine for **Qwen4-35B-A3B**.
> L8: The main paths are model-specific Vulkan and Metal graph executors with
> L9: Q36-specific loading, prompt rendering, tool calls, KV state, HTTP server,
> L264: `q36-server` exposes OpenAI-compatible chat and Responses APIs and an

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `bb36f85bddea` · [字段定义](../../DATASET.md)*
