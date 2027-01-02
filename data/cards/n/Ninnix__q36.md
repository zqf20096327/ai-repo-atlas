# Ninnix/q36

⭐ 122 · C · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**面向 AMD BC-250 与 Apple Silicon 的特定模型本地推理引擎**

QuarkStar 是一个自包含、刻意窄化的本地推理引擎，主推 Qwen4-35B-A3B，另支持 Qwen3.8-27B、Inkling 2 Mini、Muse Glimmer 1.5 等少数模型（L3-L7），明确声明不是通用 GGUF 运行器。提供模型专属的 Vulkan（Linux）与 Metal（Apple Silicon）图执行器，内置 HTTP 服务器、多轮 CLI、原生编码 Agent 与 MTP 投机解码；针对 BC-250 调优快路径，支持 SSD 流式加载与双卡分布式。项目自带 GGUF 下载脚本与校验，README 声明代码由 AI 编码代理深度参与开发（L76），当前为 alpha 阶段（L115）。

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

- Vulkan 与 Metal 两条原生 GPU 后端，BC-250 快路径按设备 ID 自动选择
- 内置编码 Agent（文件/搜索/shell/进程/网页工具）与 OpenAI 兼容 HTTP 服务器
- SSD 流式加载与双板分布式，可在 16 GB 统一内存设备运行
- MTP 投机解码与压缩 KV 缓存，上下文最高 1,048,576 tokens

## 适用场景

- 在 150 美元的 BC-250 主板上本地跑大模型
- 在 Apple Silicon 上用同一套 CLI/Agent/服务器做本地推理
- 本地运行编码 Agent 修测试、读代码
- 无独立显卡预算时用 SSD 流式跑超上下文模型

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **QuarkStar** is a small native inference engine for **Qwen4-35B-A3B**.
> L9: The main paths are model-specific Vulkan and Metal graph executors with
> L34: * You can run a quite capable model on your very cheap hardware, a $150 machine,

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/q36 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 86 --> 122
    line [89, 90, 92, 96, 97, 99, 100, 102, 104, 105, 106, 109, 110, 112, 117, 119, 119]
```

2026-12-03 89 → 2027-01-02 119（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9b9e56599f37` · [字段定义](../../DATASET.md)*
