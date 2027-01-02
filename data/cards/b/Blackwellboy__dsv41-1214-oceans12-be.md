# Blackwellboy/dsv41-1214-oceans12-be

⭐ 18 · Shell · 推送 2026-12-31 · [GitHub](https://github.com/Blackwellboy/dsv41-1214-oceans12-be) · 组织维护

**在两台 DGX Spark 上本地运行无审查 DeepSeek-V4.1-Flash 的推理服务**

针对双 DGX Spark（GB10）硬件的 DeepSeek-V4.1-Flash-1214 无审查权重部署方案：install.sh 一条命令完成引擎安装、权重下载校验、按 Spark 切分并启动服务，通过 head Spark 暴露 OpenAI/Anthropic 风格 API，1M token 上下文，支持最多 24 路并发会话、可选视觉输入与工具调用。提供速度模式（跳过部分专家换取更快生成）与'更近权重'附加文件以降低损失。限制：需两台 DGX Spark、约 610 GiB 安装磁盘、速度模式有精度代价。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 install.sh 完成引擎安装、权重下载校验与双机切分
- OpenAI/Anthropic 风格 API（/v1/chat/completions 等三个端点），1,048,576 token 上下文
- 可选速度模式（TRIM_OFF）与 closer-weights 附加文件，附质量对比数据
- 支持视觉输入（VISION=1）与工具调用，Docker 运行方式可选

## 适用场景

- 在两台 DGX Spark 之间用一根线缆跑满血本地 DeepSeek
- 给本地应用提供 OpenAI 兼容的自托管对话 API
- 需要无审查模型权重的本地推理部署

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: |Engine|prebuilt files in `engine/` (aarch64, CUDA 13, two halves of one server); no weights inside. Which source a
> L20: |API|`/v1/chat/completions`, `/v1/responses`, `/v1/messages` on the head Spark, port 8000|

## 星数曲线

```mermaid
xychart-beta
    title "Blackwellboy/dsv41-1214-oceans12-be 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2027-01-01 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `f5d1d585c1a8` · [字段定义](../../DATASET.md)*
