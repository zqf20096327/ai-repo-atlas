# LottoLottoLotto/endpointmaxxing

⭐ 20 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/LottoLottoLotto/endpointmaxxing) · [官网](https://localmaxxing.com) · 个人维护

**统一 CLI 与网关，一站式启动本地推理引擎并暴露单一端点**

emx 是一个 Go 编写的命令行工具，为多种本地推理引擎（llama.cpp、vLLM、SGLang 等）提供统一管理层：通过 YAML manifest 声明各引擎的安装、启动与健康检查方式，将统一参数翻译为各引擎自身参数，并前置一个 OpenAI/Anthropic 兼容网关，提供 API 密钥、角色、配额、用量记账、prompt 策略与审计文件。支持按模型元数据路由到可用引擎、GPU 放置与多机 mesh。发布预编译二进制，源码构建需 Go 1.26+；目前为 pre-1.0，接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 YAML manifest 接入引擎，无引擎专属代码
- 统一参数（--ctx/--gpus/--tp 等）翻译为各引擎自身参数
- OpenAI/Anthropic 兼容网关，按 model 字段跨引擎与加速器路由，按需启动模型
- 多机 mesh、GPU 放置与 LRU 逐出，支持 NVIDIA GPU 与 Tenstorrent 卡

## 适用场景

- 在自有 GPU/Tenstorrent 硬件上用统一端点服务多个本地模型
- 为客户端和 agent 提供带密钥与配额的稳定推理端点
- 以 systemd 服务运行生产级网关并采集 Prometheus 指标
- 以 MCP 工具形式把管理命令暴露给 agent

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: behavior. EndpointMaxxing puts a common layer over them: `emx` launches local
> L98: - **One endpoint.** `emx serve` provides a single OpenAI- and
> L130:  `emx mcp` serves the commands as MCP tools

## 星数曲线

```mermaid
xychart-beta
    title "LottoLottoLotto/endpointmaxxing 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 11 --> 21
    line [12, 15, 16, 17, 19, 20, 20]
```

2026-11-29 12 → 2026-12-26 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1f63be72e2ee` · [字段定义](../../DATASET.md)*
