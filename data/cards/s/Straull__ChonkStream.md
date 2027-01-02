# Straull/ChonkStream

⭐ 5 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Straull/ChonkStream) · 个人维护

**让消费级 PC 在内存受限下本地运行 Mistral 5 Nano 的推理引擎**

用 C++20 与 CUDA 从零实现的推理引擎，针对消费级硬件运行 95B 参数的 Mistral 5 Nano（MoE，63 GB 权重）：稠密权重置于 VRAM，专家按使用频率动态分布在 GPU/RAM/NVMe 三层，RAM 中的专家以 MXFP4 紧凑记录保存。内置自托管聊天页、OpenAI 风格 chat completions 服务（含工具调用与图像输入）、MCP 服务器与终端用法。仅支持 Windows 11 64 位，需 16 GB VRAM、AVX-512（或 AVX2 回退）、32 GB RAM 与 NVMe SSD；权重需用户自行按模型许可下载，仓库不含权重，与 Mistral AI 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU/RAM/NVMe 三层动态专家放置，从用户对话学习放置策略
- MXFP4 专家紧凑记录与 BF16 权重无损打包，AVX-512/AVX2 内核结果位一致
- 上下文默认 262,144，可扩至 1,048,576 tokens，长文档状态可保存复用
- OpenAI 风格 API、自托管聊天页、工具与 MCP 服务器（默认关闭）

## 适用场景

- 在一块 16 GB 显存的消费级显卡上本地运行 95B MoE 模型
- 通过 OpenAI 风格接口把本地模型接入现有客户端
- 在本地处理超长文档并复用其上下文状态

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: ChonkStream is a standalone C++20 and CUDA inference engine for Mistral 5 Nano (a 95B-parameter mixture of experts,
> L23: - OpenAI-style chat completions with tool calls, images, log probabilities, stop strings and a thinking budget.
> L161: |OpenAI-style server|`dist\nc.exe serve --quit-on-stdin` (`POST /v1/chat/completions` on port 8080)|

## 星数曲线

```mermaid
xychart-beta
    title "Straull/ChonkStream 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-23 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `b5302a68457f` · [字段定义](../../DATASET.md)*
