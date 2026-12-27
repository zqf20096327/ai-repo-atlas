# Ninnix/q36

⭐ 110 · C · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**面向 AMD BC-250 与 Apple Silicon 的特定 Qwen 模型本地推理引擎**

QuarkStar（q36）是自包含的本地推理引擎，运行 Qwen4-35B-A3B、Qwen3.8-27B、Qwen3.6-35B-A3B、Inkling 2 Mini 等指定 GGUF 模型，不作为通用 GGUF runner。提供模型专属的 Vulkan（Linux）与 Metal（Apple Silicon）图执行器及 CPU 参考运行时，附带 CLI 多轮对话、内置工具的编码 agent、OpenAI 兼容 HTTP 服务器、投机解码（MTP）、视觉输入与方向转向向量。源码构建，主要面向 16 GB 级廉价设备与 24/32 GB 工作站；项目声明 alpha 质量，模型可能被替换移除。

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

- 模型专属 Vulkan/Metal 图执行器，BC-250 为主要调优设备
- 内置编码 agent：文件、搜索、shell、进程、Web 工具与会话保存恢复
- q36-server 暴露 OpenAI 兼容 chat 与 Responses API
- 支持 MTP 投机解码、SSD streaming、视觉输入与方向转向

## 适用场景

- 在 $150 的 BC-250 机器上本地运行 35B 级 Qwen 模型
- 在 Apple Silicon 上用 Metal 运行同一套 CLI/agent/服务器
- 本地编码 agent 检查测试并修复失败
- 通过 HTTP API 接入 Pi/OpenCode/Hermes Agent/Claude Code 等客户端

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **QuarkStar** is a small native inference engine for **Qwen4-35B-A3B**.
> L8: The main paths are model-specific Vulkan and Metal graph executors with
> L17: Supported runtimes:

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/q36 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-27"]
    y-axis "stars" 85 --> 112
    line [87, 88, 89, 90, 92, 96, 97, 99, 100, 102, 104, 105, 106, 109, 110, 110]
```

2026-11-28 87 → 2026-12-27 110（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `50fa10497fa6` · [字段定义](../../DATASET.md)*
