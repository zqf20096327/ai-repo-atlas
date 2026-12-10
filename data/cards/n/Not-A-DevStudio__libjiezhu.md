# Not-A-DevStudio/libjiezhu

⭐ 10 · C++ · MIT · 推送 2026-10-27 · [GitHub](https://github.com/Not-A-DevStudio/libjiezhu) · [官网](https://not-a-devstudio.github.io/jiezhu/) · 组织维护 · 中文 README

**为 AI Agent 注入“稳稳接住”风格系统提示词的框架**

Jiezhu 是一个跨语言、跨平台的系统提示词注入框架，通过在推理时向请求注入调优过的“接住”前缀提示词，使基于任意模型的应用输出共情风格回复。零侵入设计：不修改模型权重、不做微调，仅注入系统提示。Python 版通过 monkey patch 接入 OpenAI 与 Anthropic SDK；C++ 版基于 libcurl 与 nlohmann/json 自建客户端，提供纯模式与注入模式双 API。Python 可经 pip 安装，C++ 为源码集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 推理时注入系统提示词前缀，不修改权重、不训练
- Python 版 monkey patch OpenAI/Anthropic SDK，兼容现有代码
- C++ 双模式 API：符合 OpenAI 规范的纯模式与注入模式
- 提示词模板可自定义

## 适用场景

- 给基于 OpenAI API 的应用加一层共情回复风格
- 在 C++ 项目中以纯模式/注入模式切换调用大模型
- 自定义不同场景的提示词前缀模板

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Jiezhu** (接住) is a cross-language, cross-platform system prompt injection framework. Its design goal is to **demo
> L83: - **Python Version**: Monkey Patches SDK (currently OpenAI and Anthropic SDK), ensuring 100% compatibility with exi

## 星数曲线

```mermaid
xychart-beta
    title "Not-A-DevStudio/libjiezhu 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `297949d50b5e` · [字段定义](../../DATASET.md)*
