# rookiestar28/ComfyUI-Doctor

⭐ 79 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/rookiestar28/ComfyUI-Doctor) · 个人维护 · 中文 README

**ComfyUI 实时调试诊断助手：捕获错误并给出修复建议**

作为 ComfyUI 自定义节点运行的实时诊断与调试套件：捕获运行时错误、识别可疑节点上下文、给出本地可操作建议，并可选接入 LLM 聊天工作流做深入排障。内置 50+ 热加载错误模式，提供画布节点定位、修复按钮、错误统计面板，支持 9 种语言界面；隐私模式可屏蔽用户名等个人信息，LLM 请求仅发送到许可的目的地（内置提供商或本地 Ollama/LM Studio），并通过加密凭据存储管理 API key。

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

- 实时捕获运行时错误并识别可疑节点上下文
- 50+ 热加载错误模式与节点级修复建议
- 可选 LLM 聊天排障，支持本地 Ollama/LM Studio 与远程提供商
- 9 种语言界面与三级隐私模式（含用户名路径屏蔽）

## 适用场景

- ComfyUI 工作流报错时定位出错节点并查看修复方案
- 通过聊天面板将错误与工作流上下文发给 LLM 分析
- 排查显存、xFormers、PyTorch 版本相关运行问题
- 多语言团队的 ComfyUI 安装维护排障

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: ComfyUI-Doctor is a real-time diagnostics and debugging assistant for ComfyUI. It captures runtime errors, identifie
> L63: - Sent LLM requests only to approved destinations: the built-in providers, local Ollama/LM Studio, and exact base U

## 星数曲线

```mermaid
xychart-beta
    title "rookiestar28/ComfyUI-Doctor 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-27"]
    y-axis "stars" 77 --> 80
    line [78, 79, 79]
```

2026-11-28 78 → 2026-12-27 79（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a6b821ba0a34` · [字段定义](../../DATASET.md)*
