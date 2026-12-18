# Vivswan/litellm-vscode-chat

⭐ 77 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Vivswan/litellm-vscode-chat) · [官网](https://marketplace.visualstudio.com/items?itemName=vivswan.litellm-vscode-chat) · 个人维护 · 中文 README

**VS Code 扩展：让 Copilot Chat 接入 LiteLLM 代理的 100+ 模型**

一个 VS Code 扩展，作为 GitHub Copilot Chat 的模型提供者，将 LiteLLM 代理接入 VS Code 聊天界面：支持聚合多个 LiteLLM 服务器、多模态输入与图像/音频输出、流式与函数调用、模型能力覆盖与手动登记、按语言范围的可选 FIM 行内补全、提交信息生成、以及通过 /litellm 命令修改扩展设置的 agent 工具。要求 VS Code 1.146+、已登录的 Copilot Chat 扩展和运行中的 LiteLLM 代理；从 Marketplace 安装，开发需 bun 编译。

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

- 统一接入 OpenAI、Anthropic、Google、AWS、Azure 等 100+ LLM
- 多服务器聚合与 cheapest/fastest 自动供应商选择
- 多模态输入（视觉、PDF、文本/JSON）与图像/音频输出
- 含服务器/模型/设置仪表盘与设置导入导出

## 适用场景

- 让 VS Code 的 Copilot Chat 使用我自己部署的 LiteLLM 代理上的模型
- 同时在多个 LiteLLM 服务器间切换和聚合模型
- 用自有代理跑行内补全和提交信息生成

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Use 100+ LLMs in VS Code with GitHub Copilot Chat powered by LiteLLM.
> L31: - LiteLLM proxy running (self-hosted or cloud)

## 星数曲线

```mermaid
xychart-beta
    title "Vivswan/litellm-vscode-chat 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-09", "2026-12-16", "2026-12-18"]
    y-axis "stars" 72 --> 78
    line [73, 74, 75, 76, 77, 77]
```

2026-11-19 73 → 2026-12-18 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8337dff7e69d` · [字段定义](../../DATASET.md)*
