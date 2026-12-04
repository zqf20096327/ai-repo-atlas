# axisvela/praxo-core-matlab

⭐ 3 · MATLAB · MIT · 推送 2026-12-03 · [GitHub](https://github.com/axisvela/praxo-core-matlab) · [官网](https://axisvela.github.io/praxo-core/languages/matlab/) · 组织维护

**面向 MATLAB/Octave 开发者的可嵌入 AI agent 框架**

PRAXO-CORE 的 MATLAB 语言实现，以 MIT 许可发布于 MATLAB File Exchange（条目 185166，v0.9.1）。提供可嵌入的 agent 运行时：内置 OpenAI 兼容、Anthropic、Gemini 三类模型接口（含 SSE 流式重组）、MCP 客户端边界、检索器、子 agent 委派、OpenTelemetry/Harmovela 事件 sink，以及策略绑定、checkpoint 存取、人工审批中断（approve/edit/reject/respond）等治理机制。README 明示 MATLAB 运行时兼容性未经验证，执行证据仅覆盖 GNU Octave 11.3.0；本仓库是镜像，源码真值在 monorepo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生支持 OpenAI 兼容、Anthropic、Gemini 三类模型接口，含 SSE 流式重组
- MCP 客户端以 transport seam 形式提供，调用方注入传输函数
- 策略绑定、checkpoint、人工审批中断（approve/edit-with-reauthorization/reject/respond）
- 17 个可运行示例与场景教程，含确定性无网络自检路径

## 适用场景

- 在 MATLAB/Octave 环境中构建带策略与审批的 agent 应用
- 需要跨 agent 会话保存与恢复对话历史的场景
- 接入 OpenAI 兼容端点并限制 agent 只能调用指定工具
- 对 agent 执行做事件外发（OpenTelemetry/Harmovela）与审计

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PRAXO-CORE (also written praxocore) is an embeddable, MIT-licensed agent framework. > **MATLAB runtime compatibility
> L23: - OpenAI-compatible model: native
> L57: |Subagent delegation|native (synchronous seam)|`praxo.subagent_run`; no asynchronous manager|

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-matlab 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8c1e79c79d78` · [字段定义](../../DATASET.md)*
