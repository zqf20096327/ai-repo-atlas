# langfuse/codex-observability-plugin

⭐ 43 · TypeScript · MIT · 推送 2026-10-28 · [GitHub](https://github.com/langfuse/codex-observability-plugin) · [官网](https://langfuse.com/integrations/developer-tools/codex) · 组织维护

**将 Codex CLI 会话遥测发送到 Langfuse 的观测插件**

面向使用 OpenAI Codex CLI 的开发者的追踪插件：通过 Codex hooks 机制将 agent 回合、模型生成、推理摘要、系统提示词、工具调用、图片、子代理线程、技能与 token 用量上传到 Langfuse。通过插件市场一条命令安装，在 config.toml 中启用，需手动信任 hook 后才上传；凭据支持 JSON 文件（全局/项目级）与环境变量，支持云、美国、日本、HIPAA 区域及自托管 Langfuse 3.95.0+。默认关闭追踪，显式开启后所有提示词与工具输入输出均会被上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 追踪 agent 回合、工具调用、子代理线程与 token 用量
- JSON 文件与环境变量双层凭据配置，环境变量优先
- 支持 trace_seed 派生确定性 trace id，供 headless 调用方预知 id
- 默认关闭追踪，需显式启用并信任 hook

## 适用场景

- 观测 Codex CLI 编码会话的模型调用与工具使用明细
- 统计编码会话的 token 消耗
- 自托管 Langfuse 收集团队 Codex 使用遥测

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Codex plugin that sends OpenAI Codex session telemetry to Langfuse. It traces agent turns, model generations, reason
> L12: codex plugin marketplace add langfuse/codex-observability-plugin
> L30: - Node.js `22` and newer

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/codex-observability-plugin 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-26", "2026-12-01"]
    y-axis "stars" 36 --> 44
    line [39, 40, 37, 41, 43, 43]
```

2026-10-29 39 → 2026-12-01 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `182c4607d209` · [字段定义](../../DATASET.md)*
