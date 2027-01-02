# kenjiknk/magi

⭐ 6 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/kenjiknk/magi) · 个人维护 · 中文 README

**三模型辩论投票的 Linux 决策应用，EVA MAGI 主题**

面向 Linux 桌面的决策应用：用户提交一个可用是/否回答的问题，三个单元（MELCHIOR/BALTHASAR/CASPER）各自以语言模型扮演不同人格独立作答，意见不一致时进行一轮辩论，按多数或全票规则给出结论、异议与附加条件。模型接口支持 Ollama、本地服务器、Claude CLI、Codex CLI、OpenCode 与 OpenRouter。以 AppImage 分发，可从源码构建。README 明确警告三票一致不构成证明，不可用于健康、安全、法律或财务决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三单元独立作答、辩论、投票，输出含异议与附加条件
- 决策规则支持多数与全票，分歧时进行第二轮
- 每单元可分配不同模型与推理力度（effort）
- 本机单元不外传数据，无常驻服务器与遥测

## 适用场景

- 对两难取舍的问题获得三个不同立场的辩论与投票
- 为桌面角色扮演或跑团生成 MAGI 式的集体裁决情节
- 用 Ollama 本地模型在不联网的情况下运行三人议会

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A Linux app where three AI models argue over your question and vote on it, like the MAGI in Evangelion.
> L35:  Model interfaces Ollama, local servers, Claude CLI, Codex CLI, OpenCode, OpenRouter
> L62: > **[OOC]** The answers are real and unedited, but each unit is a language model playing a character.

## 星数曲线

```mermaid
xychart-beta
    title "kenjiknk/magi 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-31 5 → 2027-01-02 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `178e040f1b00` · [字段定义](../../DATASET.md)*
