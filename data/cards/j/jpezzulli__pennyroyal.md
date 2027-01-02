# jpezzulli/pennyroyal

⭐ 242 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/jpezzulli/pennyroyal) · [官网](https://msoexpert.com) · 个人维护

**面向 RTX PRO 6000 的双模型本地推理引擎**

针对 1–2 块 NVIDIA RTX PRO 6000 Blackwell GPU 的专用推理引擎，服务 Qwen3.8 Flash-Next 与 Mistral 5 NemoChonk Nano 两个模型的升级版格式。基于 SGLang 与 FlashInfer 构建 SM120 内核，提供自定义 Rust HTTP 服务器（OpenAI Chat Completions、Responses、Anthropic Messages 接口）、HiCache/NIXL 长对话从内存或 NVMe 恢复、投机解码校验、专家尺度无损压缩。单卡最长支持每请求 524,288/1,048,576 token。已弃用 Python HTTP 服务器与 Python 缓存树。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 SGLang 与 FlashInfer 的 SM120 内核：稀疏注意力、投机校验、量化专家执行
- HiCache 与 NIXL 支持从系统内存或 NVMe 恢复长对话（含循环状态与稀疏注意力索引）
- Rust HTTP 服务器提供 OpenAI 与 Anthropic 兼容接口、流式、工具调用与多模态输入
- 同一原生构建或 Docker 镜像通过启动配置文件选择两个模型

## 适用场景

- 在 RTX PRO 6000 上本地运行超长上下文代码与推理工作负载
- 为 agent 工作流提供低首 token 延迟的工具调用服务
- 服务重启或对话编辑后从缓存恢复长对话

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L16: Penny Royal is a specialized inference engine for **Qwen3.8 Flash-Next** and **Mistral 5 NemoChonk Nano (LeChonk)**
> L18: Penny Royal builds on SGLang and FlashInfer with SM120 kernels for sparse attention, speculative verification and q
> L68: Both profiles serve OpenAI Chat Completions, Responses and Anthropic Messages through Penny Royal’s Rust frontend. 

## 星数曲线

```mermaid
xychart-beta
    title "jpezzulli/pennyroyal 星数(近 10 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 219 --> 244
    line [221, 226, 230, 231, 230, 236, 241, 242, 241, 241]
```

2026-12-20 221 → 2027-01-02 241（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0d8438cd1446` · [字段定义](../../DATASET.md)*
