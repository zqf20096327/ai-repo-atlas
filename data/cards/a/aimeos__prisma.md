# aimeos/prisma

⭐ 253 · PHP · MIT · 推送 2027-01-01 · [GitHub](https://github.com/aimeos/prisma) · [官网](https://php-prisma.org) · 组织维护

**PHP 多媒体 LLM 统一接入库：一套接口调用 40+ 提供商**

面向 PHP 应用开发者的 LLM 集成包，将音频、图像、文本、视频四类模型能力收敛为统一接口：音频含转写/配音/去噪/分离音轨，图像含生成/抠图/OCR/放大/向量化，文本含流式生成/结构化输出/翻译/嵌入，视频含生成/擦除/扩帧等。支持工具调用、系统提示、思考预算、异步任务轮询与限流信息读取。通过 Composer 安装，文本生成可指向 OpenAI/Anthropic 兼容网关。各能力对提供商的支持程度以表格逐项标注（yes/beta/-）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 音频/图像/文本/视频四类 API，统一接口调用 40+ 提供商
- 文本支持流式、结构化输出、citations、工具调用与思考预算
- 支持 OpenAI-compatible 与 Anthropic-compatible 网关（Responses/Chat Completions）
- 异步任务轮询、取消与 Guzzle 客户端重试配置

## 适用场景

- 在 PHP 项目中生成图像/视频/语音内容
- 为应用接入多家文本模型并保留可切换性
- 用统一接口做图片 OCR、背景移除、放大等媒体处理
- 通过兼容网关接入本地或自建推理服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Light-weight PHP package for integrating multi-media and text related Large Language Models (LLMs) into your applica
> L109: ## Supported providers
> L298: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "aimeos/prisma 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2027-01-02"]
    y-axis "stars" 249 --> 254
    line [250, 251, 252, 253, 253]
```

2026-12-04 250 → 2027-01-02 253（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3309ad70a4bb` · [字段定义](../../DATASET.md)*
