# HenryZ838978/deepseek-harness

⭐ 48 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/HenryZ838978/deepseek-harness) · [官网](https://github.com/HenryZ838978/deepseek-harness) · 个人维护

**DeepSeek V4 API 协议行为审计与探针工具（CLI/库/MCP/Skill 四形态）**

针对 DeepSeek V4-Pro/V4-Flash OpenAI 兼容 API 的 16 项未文档化线缆协议行为，提供可复现探针与 spec 合同，以 Python 库、CLI（dsh doctor --node，12 项探针）、MCP server、Anthropic Skill 四种形式分发同一协议契约。覆盖 reasoning_content 必须回传、思考模式 token 开销、前缀缓存 256 块对齐与 1,024 token 激活阈值、并行工具调用的流式分块聚合等。另对官方 Node 运行时 @deepseek-ai/dsh 做缺陷探测，并给出缓存命中降低约 50 倍输入成本的实测曲线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- dsh doctor --node 提供 12 项针对官方 Node 运行时的探针，每项输出 WARN/FAIL 与具体修复建议
- 同一 spec/ 源以 pip 包、CLI、MCP server、Anthropic Skill 四种格式分发
- 记录前缀缓存命中条件：1,024 token 激活阈值与 256 token 块对齐
- 维护 dated provenance 时间线与第三方注册表可核验的审计记录

## 适用场景

- 排查 DeepSeek 多轮对话中 reasoning_content 省略导致的 HTTP 400
- 诊断官方 dsh Node 运行时的插件、日志与子代理环境变量问题
- 调优长对话前缀缓存命中率以降低输入成本
- 在 LangChain/自定义代理中按协议契约封装 DeepSeek 调用

## 场景标签

 · 领域:LLM 基础设施/协议适配与审计

## 证据(README 行号)

> L85: This repository is a pure harness — the `reasoning_content` round-trip, thinking-mode token
> L203: The goal of this repository is to characterize each behaviour with a reproducible probe, codify the resulting cont
> L51: Twelve probes for `@deepseek-ai/dsh`

## 星数曲线

```mermaid
xychart-beta
    title "HenryZ838978/deepseek-harness 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 46 --> 49
    line [47, 48, 47, 48, 48]
```

2026-10-29 47 → 2026-12-01 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `80b757abf0de` · [字段定义](../../DATASET.md)*
