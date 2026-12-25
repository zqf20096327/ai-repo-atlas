# francordel/myrtia

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/francordel/myrtia) · [官网](https://myrtia.ai) · 个人维护

**对 LLM 与 AI agent 做多智能体红队测试的开源框架**

基于 IBM ARES 构建的开源红队测试框架：由多个攻击者模型组成议事会，各自提出对抗性提示、交叉批评并按 Borda 投票选出最强候选，主席模型综合后发给目标模型，内置评审按 0–5 危害分级。提供 22 种攻击（含 ARESS 议事会包、NVIDIA garak 与 Microsoft PyRIT 插件适配器）、逐回合实时 Web 界面与 ASR 统计。模型运行于 Ollama/vLLM 等 OpenAI 兼容端点，本体的 HTTP 调用轻量。默认路径本地 Ollama 免 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型议事会机制：提议→交叉批评→Borda 投票→主席综合
- 22 种攻击，含 garak 与 PyRIT 插件包适配器
- 逐回合实时流式 Web 界面与 ASR 分析面板
- 内置 HarmBench 目标，可下载 JailbreakBench/AdvBench/StrongREJECT 数据集

## 适用场景

- 上线前对自部署 LLM 服务做越狱攻击测试
- 对比不同攻击策略在目标模型上的成功率
- 组织红队演练并导出审计报告

## 场景标签

`多智能体` `模型评测` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Agent-native red teaming for large language models and AI agents.**
> L240: Myrtia is an open-source framework for **red teaming large language models and AI agents**.
> L248: Library and CLI tools such as IBM **ARES** and NVIDIA **garak** are the reference point for LLM

## 星数曲线

```mermaid
xychart-beta
    title "francordel/myrtia 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-14", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 36 --> 42
    line [37, 39, 40, 41, 41]
```

2026-11-26 37 → 2026-12-25 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0581d1680b3f` · [字段定义](../../DATASET.md)*
