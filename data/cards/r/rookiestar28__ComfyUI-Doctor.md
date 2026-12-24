# rookiestar28/ComfyUI-Doctor

⭐ 79 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rookiestar28/ComfyUI-Doctor) · 个人维护

**ComfyUI 实时诊断调试扩展：捕获报错、定位节点、给出修复建议**

作为 ComfyUI 自定义节点扩展提供的实时诊断与调试套件：捕获运行时错误、识别出错节点、给出可执行的本地修复建议，并提供可选的 LLM 对话工作流做深入排障。内置 50+ 可热加载的修复模式，支持在画布上定位错误节点并按建议应用修复；内置提供商与本地 Ollama/LM Studio 通道，凭据存于服务端加密存储，支持 9 种语言界面。诊断检查在主事件循环外限时执行，仅向许可的目的地发送 LLM 请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时捕获运行时错误并识别出错节点上下文，给出本地修复建议
- 内置 50+ 可热加载的修复模式
- 可选 LLM 对话排障，支持内置提供商与本地 Ollama/LM Studio，白名单外地址拒绝请求
- 9 种语言界面与隐私模式控制

## 适用场景

- 排查 ComfyUI 工作流中的节点报错与链接缺失
- 在画布上快速定位出错节点并应用修复建议
- 需要本地或自选 LLM 配合的排障对话

## 场景标签

 · 领域:AI 工作流开发工具/调试

## 证据(README 行号)

> L7: ComfyUI-Doctor is a real-time diagnostics and debugging assistant for ComfyUI. It captures runtime errors, identifie
> L51: - Sent LLM requests only to approved destinations: the built-in providers, local Ollama/LM Studio, and exact base U

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-Doctor 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-24"]
    y-axis "stars" 75 --> 80
    line [76, 77, 78, 79, 79]
```

2026-11-25 76 → 2026-12-24 79（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d8de73a289c6` · [字段定义](../../DATASET.md)*
