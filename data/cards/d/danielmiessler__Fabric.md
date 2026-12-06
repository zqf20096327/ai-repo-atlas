# danielmiessler/Fabric

⭐ 44,861 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**面向开发者的 AI 提示词（Pattern）组织与多后端调用 CLI 框架**

一个用于整合 AI 能力到日常工具链的开源框架：将提示词按真实任务组织为可复用的 Patterns，用户可通过命令行、REST API 或接入自己常用工具的方式调用；支持按 Pattern 配置模型映射、为所有 Pattern 生成 shell 别名，并提供 10 种语言的 setup 国际化。支持大量云端与本地模型后端，通过统一 setup 流程配置 API key，本地模型可通过 Ollama、LM Studio 等接入，无需强制依赖任何单一厂商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.7 天,年发版 100,252 位贡献者
- 涨星:近 1 天 **+28**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 76,472(100 个 release)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / OLLAMA

## 能力要点

- 按任务组织的提示词集合（Patterns），支持自定义 Pattern 与别名
- 大量原生与 OpenAI 兼容后端接入，含 Ollama/LM Studio 本地模型
- 提供 REST API、Swagger 文档、Docker 镜像与多平台二进制（含 ARM）
- 支持 OpenAI speech-to-text 转录与 YouTube/播客内容提取等 Pattern

## 适用场景

- 将分散的常用提示词集中管理并在 CLI 中直接调用
- 在终端中用统一的命令接口调用多家模型后端
- 为 YouTube 视频、论文、长文档等生成摘要与分析

## 场景标签

`提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L324: Run `fabric --setup` to configure your preferred provider(s), or use `fabric --listvendors` to see all available v

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 44369 --> 44905
    line [44413, 44585, 44595, 44603, 44613, 44627, 44636, 44643, 44647, 44656, 44660, 44668, 44683, 44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861]
```

2026-11-06 44,413 → 2026-12-06 44,861（+448）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e498d5c8ef6f` · [字段定义](../../DATASET.md)*
