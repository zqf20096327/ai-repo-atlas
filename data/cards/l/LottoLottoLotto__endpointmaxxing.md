# LottoLottoLotto/endpointmaxxing

⭐ 20 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/LottoLottoLotto/endpointmaxxing) · [官网](https://localmaxxing.com) · 个人维护

**本地推理引擎的统一 CLI 与 OpenAI 兼容网关**

emx 是一个管理本地推理引擎的 CLI 与网关：通过 YAML manifest 接入 llama.cpp、vLLM、SGLang 等引擎，将各引擎的启动参数、就绪检查与关闭行为统一为一套标志；`emx serve` 提供单一 OpenAI/Anthropic 兼容端点，带 API key、角色、配额、用量记账、提示词策略与审计文件。支持 GPU 显存检查与 LRU 驱逐、多机 mesh 组网、崩溃自动重启、systemd 服务安装，并通过 `emx mcp` 把命令暴露为 MCP 工具。构建需 Go 1.26+，当前为 pre-1.0，接口可能变动。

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

- YAML manifest 统一接入引擎，无引擎专属代码，统一标志翻译为各引擎参数
- 单一 OpenAI/Anthropic 兼容网关，按 model 字段路由并按需启动模型
- GPU 显存检查与 LRU 模型驱逐，多机 mesh 组网共享一个端点
- 每命令可输出 JSON、`emx mcp` 将命令暴露为 MCP 工具

## 适用场景

- 在自己的 NVIDIA/AMD GPU 或 Apple silicon 上用统一端点跑多个引擎
- 为客户端和 agent 提供带配额与审计的稳定推理端点
- 多台机器组网成一个共享密钥的推理入口
- 检测机器上已运行的 vLLM/Ollama/LM Studio 服务并纳入网关路由

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: behavior. EndpointMaxxing puts a common layer over them: `emx` launches local
> L9: Anthropic-compatible gateway with API keys, roles, quotas, usage accounting,
> L99: - **One endpoint.** `emx serve` provides a single OpenAI- and

## 星数曲线

```mermaid
xychart-beta
    title "LottoLottoLotto/endpointmaxxing 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-16", "2026-12-24", "2026-12-28"]
    y-axis "stars" 11 --> 21
    line [12, 15, 16, 17, 19, 20, 20]
```

2026-11-29 12 → 2026-12-28 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `dd2dc846cb2e` · [字段定义](../../DATASET.md)*
