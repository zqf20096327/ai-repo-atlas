# ServiceNow/eva

⭐ 249 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ServiceNow/eva) · [官网](https://servicenow.github.io/eva/) · 组织维护

**面向对话语音 Agent 的端到端自动评测框架**

EVA 由 ServiceNow 发布，用于对对话式语音 Agent 做端到端评测：以 bot-to-bot 架构运行完整多轮语音对话，无需人工听审，从语音输入到评分输出全程自动化。评分分两个维度——任务完成准确性（EVA-A）与交互体验（EVA-X），内置 213 个企业场景、扰动套件（背景噪声、口音、连接退化）与 Streamlit 配置/分析应用。运行需配置 LLM、STT、TTS 等多个 API key，支持 cascade 与两种替代 caller。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bot-to-bot 自动化评测，输出 EVA-A/EVA-X 两类指标
- 213 个企业场景与扰动套件（噪声/口音/连接退化）
- 运行前对每个配置模型发送预检请求并即时中止失败配置
- Streamlit 配置编辑器与结果分析应用，支持 Docker 运行

## 适用场景

- 发布前对语音 Agent 做多轮对话自动化评测
- 在噪声、口音等真实音频条件下测试语音 Agent
- 在多个 LLM/STT/TTS 配置之间批量跑评测并对比结果
- 扩展新语言并生成对应 WER 归一化规则

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: **EVA** is an open-source evaluation framework for conversational voice agents that scores complete, multi-turn spo
> L16: Using a realistic **bot-to-bot architecture**, EVA runs fully automated evaluations without human listeners — end t

## 星数曲线

```mermaid
xychart-beta
    title "ServiceNow/eva 星数(近 12 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 235 --> 250
    line [236, 239, 240, 241, 242, 243, 242, 244, 245, 246, 247, 249]
```

2026-11-11 236 → 2026-12-10 249（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dda2f8ce092f` · [字段定义](../../DATASET.md)*
