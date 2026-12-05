# rookiestar28/ComfyUI-Doctor

⭐ 79 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/rookiestar28/ComfyUI-Doctor) · 个人维护 · 中文 README

**ComfyUI 实时诊断调试套件，面向 ComfyUI 用户排错**

以 ComfyUI 自定义节点形式提供的实时诊断与调试工具：捕获运行时错误、定位问题节点、给出本地化修复建议，内置 50+ 热更新模式库，并可选接入 LLM 聊天工作流做深度排查。支持本地 Ollama/LM Studio 及内置 provider，凭据加密存储，聊天回复经过安全渲染。提供九种语言的界面，覆盖 Desktop、ComfyUI 内置前端与独立前端等多种宿主版本契约。开发工具链要求 Node.js >=18 <26。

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

- 实时捕获运行时错误并给出节点级修复建议，50+ 热更新模式
- 可选 LLM 聊天排查，支持本地 Ollama/LM Studio 与自定义白名单 base URL
- 9 种语言界面与凭据加密存储
- 版本感知的宿主兼容性契约覆盖（Desktop/内置/独立前端）

## 适用场景

- 排查 ComfyUI 工作流的报错与节点配置问题
- 通过对话让 LLM 协助分析复杂故障
- 检测缺失模型资源与版本不兼容问题

## 场景标签

 · 领域:开发者工具/AI 图像生成工作流调试

## 证据(README 行号)

> L7: ComfyUI-Doctor is a real-time diagnostics and debugging assistant for ComfyUI. It captures runtime errors, identifie
> L36: - Sent LLM requests only to approved destinations: the built-in providers, local Ollama/LM Studio, and exact base U

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-Doctor 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05"]
    y-axis "stars" 75 --> 80
    line [77, 76, 77, 78, 79, 79]
```

2026-11-02 77 → 2026-12-05 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ed07e059c12c` · [字段定义](../../DATASET.md)*
