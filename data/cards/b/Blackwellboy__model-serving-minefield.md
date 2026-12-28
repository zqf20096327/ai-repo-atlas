# Blackwellboy/model-serving-minefield

⭐ 184 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Blackwellboy/model-serving-minefield) · 组织维护

**LLM 部署链路陷阱登记库：按症状定位产生错误测量的 serving bug**

收录 172 条 LLM serving 路径上的陷阱条目（chat template、tool parser、reasoning 字段、量化 kernel 路径、容器工具链、KV 分配、评测框架、版本漂移等），每条按症状先行组织：观察到的现象、机制、受影响的栈与构建、用于捕获的检查项与修复方法，并带五级证据状态（reproduced here / contributor-measured / reported by others 等）。配套 pipx 可安装的 CLI（msmf），提供症状匹配、配置文件离线扫描、有界只读 live doctor、MCP server 与 agent 引导文件，172 条中 131 条有自动检查。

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

## 能力要点

- 172 条症状先行的陷阱条目，五级证据状态标签区分可复现与仅报告
- CLI 支持症状匹配、本地配置/日志/模型文件离线扫描与只读端点 doctor
- 提供 MCP server、agent 引导文件与 Hermes 插件接入 AI agent 工作流
- 负面证据公开：未复现、被阻塞的候选单独归档并标注

## 适用场景

- 发布 A/B 基准前按 playbook 逐项检查 serving 配置
- 端点行为异常（空回复、thinking 单轮失效）时按症状快速定位陷阱
- 让 AI agent 读取日志后按登记库做分诊与确认检查

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L61: 131 of the 172 traps have at least one automatic check
> L121: **MCP user:** run `minefield-mcp` over stdio. It exposes search,
> L156:  vLLM, llama.cpp and GGUF,

## 星数曲线

```mermaid
xychart-beta
    title "Blackwellboy/model-serving-minefield 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 177 --> 185
    line [179, 178, 179, 180, 182, 183, 184, 184]
```

2026-11-29 179 → 2026-12-28 184（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4499e7ddeb82` · [字段定义](../../DATASET.md)*
