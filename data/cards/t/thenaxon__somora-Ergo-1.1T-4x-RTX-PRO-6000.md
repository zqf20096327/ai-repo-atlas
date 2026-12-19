# thenaxon/somora-Ergo-1.1T-4x-RTX-PRO-6000

⭐ 4 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/thenaxon/somora-Ergo-1.1T-4x-RTX-PRO-6000) · [官网](https://somora.ai) · 个人维护

**在单机4×RTX PRO 6000上以vLLM部署Amazon Ergo 1.1T的部署配方**

一个部署配方（recipe）仓库：在单台 x86-64 Linux 主机的四张 RTX PRO 6000 Blackwell PCIe 卡上，通过 vLLM 的 OpenAI 兼容 API 服务 Amazon Ergo 1.1T 模型。目标权重使用 2.50 bpw EXL3，草稿模型用 4-bit DSpark 做推测解码，配置 500k 上下文与 8 个并发序列槽。提供 start.sh 启动器完成下载、镜像构建、TP4 分片准备与质量门校验，支持 .env 配置覆盖、复用已有分片与 DRY_RUN 调试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单主机 PCIe 四卡 TP4 部署，500,000 token 上下文与 8 序列槽
- EXL3 2.5 bpw 目标权重 + 4-bit DSpark 草稿的推测解码
- vLLM OpenAI 兼容 API，支持 function tool-call 解析与 thinking 开关
- 启动器自动检查 GPU/显存/内存/磁盘空间并运行六任务质量门

## 适用场景

- 在本地工作站上长上下文推理 Ergo 1.1T
- 为需要 250k–500k prompt 的任务搭建自托管推理端点
- 用 vLLM OpenAI 兼容接口接入现有应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: This recipe serves Amazon Ergo 1.1T on four RTX PRO 6000 Blackwell cards in one x86-64 Linux host. It pairs Mia's 2.
> L38: To persist overrides, copy `.env.example` to `.env` and edit it before starting. The launcher downloads the pinned 

## 星数曲线

```mermaid
xychart-beta
    title "thenaxon/somora-Ergo-1.1T-4x-RTX-PRO-6000 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-19 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b5e944202d53` · [字段定义](../../DATASET.md)*
