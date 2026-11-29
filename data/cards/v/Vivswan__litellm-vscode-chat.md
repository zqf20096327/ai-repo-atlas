# Vivswan/litellm-vscode-chat

⭐ 75 · TypeScript · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/Vivswan/litellm-vscode-chat) · [官网](https://marketplace.visualstudio.com/items?itemName=vivswan.litellm-vscode-chat) · 个人维护

**让 VS Code Copilot Chat 接入 100+ LLM 的 LiteLLM 扩展**

VS Code 扩展：通过 LiteLLM 代理为 GitHub Copilot Chat 提供统一的 100+ 模型接入，支持多服务器聚合、流式、函数调用、多模态输入输出、内联补全（FIM）与可选 agent 工具。提供仪表板面板管理服务器与模型，设置可导出导入。要求 VS Code 1.146+、已登录的 Copilot Chat 扩展及运行中的 LiteLLM 代理；从 Marketplace 安装，开发需 bun 从源码构建。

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

- 多 LiteLLM 服务器同时接入并聚合模型
- 多模态输入（视觉/PDF/文档）与图像/音频输出
- cheapest/fastest 自动供应商选择模式
- 设置导出导入与隐私说明表（数据去向逐项列出）

## 适用场景

- 在 Copilot Chat 中使用自有 LiteLLM 代理上的模型
- 同时连接多个 LLM 网关并统一管理模型列表
- 用自建代理生成提交信息与内联补全

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Use 100+ LLMs in VS Code with GitHub Copilot Chat powered by LiteLLM.
> L15: - Access 100+ LLMs (OpenAI, Anthropic, Google, AWS, Azure, and more) through a unified API
> L31: - LiteLLM proxy running (self-hosted or cloud)

## 星数曲线

```mermaid
xychart-beta
    title "Vivswan/litellm-vscode-chat 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-20", "2026-11-26", "2026-11-29"]
    y-axis "stars" 68 --> 76
    line [69, 70, 71, 69, 72, 73, 74, 75, 75]
```

2026-10-27 69 → 2026-11-29 75（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8a744b8c6882` · [字段定义](../../DATASET.md)*
