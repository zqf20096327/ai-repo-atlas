# Ninnix/q36

⭐ 110 · C · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**面向 AMD BC-250 与 Apple Silicon 的本地 LLM 推理引擎**

QuarkStar 是针对少数特定开源权重模型（Qwen4-35B-A3B 等）的本地推理引擎，非通用 GGUF 运行器；提供模型专属的 Vulkan（Linux，主测设备为 AMD BC-250）与 Metal（Apple Silicon M1+）图执行器，并内置交互式 CLI、编码 Agent、兼容 OpenAI/Anthropic 的 HTTP 服务器。附带模型下载脚本（含 SHA-256 校验）、支持 SSD 流式读取与投机解码（MTP）。需源码编译；Windows 目前不是构建目标；自述处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型专属 Vulkan/Metal 图执行器，BC-250 为首要测试设备
- 内置编码 Agent（文件/搜索/shell/网络工具）与会话保存恢复
- q36-server 提供 OpenAI 兼容与 Anthropic 兼容 API
- 支持 SSD 流式读取与 MTP 投机解码（--mtp）

## 适用场景

- 在便宜的 BC-250 主机上通过 SSD 流式运行大模型推理
- 在 Apple Silicon Mac 上本地跑同一套 CLI/Agent/服务器
- 本地编码 Agent 完成检查测试、修复失败等任务

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **QuarkStar** is a small native inference engine for **Qwen4-35B-A3B**.
> L6: It is self-contained and deliberately narrow, not a general GGUF runner.
> L9: Q36-specific loading, prompt rendering, tool calls, KV state, HTTP server,

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/q36 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 85 --> 112
    line [87, 88, 89, 90, 92, 96, 97, 99, 100, 102, 104, 105, 106, 109, 110, 110]
```

2026-11-26 87 → 2026-12-25 110（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9a4123c7fa00` · [字段定义](../../DATASET.md)*
