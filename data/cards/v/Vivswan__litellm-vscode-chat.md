# Vivswan/litellm-vscode-chat

⭐ 77 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Vivswan/litellm-vscode-chat) · [官网](https://marketplace.visualstudio.com/items?itemName=vivswan.litellm-vscode-chat) · 个人维护 · 中文 README

**让 VS Code Copilot Chat 通过 LiteLLM 使用 100+ 模型的扩展**

一个 VS Code 扩展，将 GitHub Copilot Chat 的模型选择接入 LiteLLM 代理：通过统一 API 使用 100+ 提供商的模型，支持多服务器聚合、多模态输入输出、流式与函数调用、能力覆盖与声明式模型注册，附带仪表盘面板、设置导入导出与隐私说明。要求 VS Code 1.150+ 并安装登录 Copilot Chat，且运行 LiteLLM proxy；可从 Marketplace 安装或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 LiteLLM 统一 API 接入 OpenAI/Anthropic/Google/AWS/Azure 等 100+ 模型
- 多服务器同时连接与模型聚合，支持 cheapest/fastest 自动选路
- 多模态输入（视觉/PDF/文本）与图像、音频输出，流式与 thinking tokens
- 仪表盘面板管理服务器、模型与设置，支持设置导入导出

## 适用场景

- 在 Copilot Chat 中使用自建 LiteLLM 代理背后的自有模型
- 同时连接多个 LiteLLM 服务器并聚合其模型列表
- 为团队配置统一网关并追踪用量与预算告警

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Use 100+ LLMs in VS Code with GitHub Copilot Chat powered by LiteLLM.
> L15: - Access 100+ LLMs (OpenAI, Anthropic, Google, AWS, Azure, and more) through a unified API
> L31: - LiteLLM proxy running (self-hosted or cloud)

## 星数曲线

```mermaid
xychart-beta
    title "Vivswan/litellm-vscode-chat 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-16", "2027-01-01"]
    y-axis "stars" 74 --> 78
    line [75, 76, 77, 77]
```

2026-12-03 75 → 2027-01-01 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d101074f4603` · [字段定义](../../DATASET.md)*
