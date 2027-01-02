# gangtao/AgentPitch

⭐ 30 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/gangtao/AgentPitch) · [官网](https://gangtao.github.io/AgentPitch/) · 个人维护 · 中文 README

**让每个球员都是 AI agent 的 LLM 足球模拟平台**

足球模拟平台：场上每个球员是一个 AI agent，用户或 LLM 为每队编写 decide() 策略函数（支持 Python/JavaScript/Rust），在沙箱内每 tick 对每名球员执行一次。运行时不调用 LLM，结果可由种子复现。提供 3D 物理引擎、真实比赛规则（越位、犯规、点球大战等）、浏览器 2D/3D 观赛视图、杯赛/联赛等竞赛模式。安装方式包括发行版程序、pip 源码安装、Docker 镜像与 uvx；界面与文档支持英语和简体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每名球员为独立 AI agent，策略以 Python/JS/Rust 代码编写并在语言专属沙箱中运行
- 支持 LLM 生成策略（OpenAI/Anthropic/Gemini/DeepSeek/OpenRouter/Ollama），运行时不调用 LLM，同种子结果可复现
- 3D 物理、真实规则（越位/犯规/加时/点球）、2D/3D 浏览器观赛与单文件 HTML 导出
- Docker 镜像、发行版独立程序与 pip/uvx 多种安装途径

## 适用场景

- 用代码或 LLM 编写战术策略并观看比赛检验效果
- 组织杯赛或联赛进行系列对抗
- 导出单文件 HTML 分享比赛回放而不泄露战术

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: An LLM-powered soccer simulation where every player on the field is an AI agent. You or a large language model writ
> L16: - **Strategies as code.** An LLM (or you) writes one `decide()` function per team in Python, JavaScript, or Rust. I
> L68: - **Run time.** In a match, series, cup, or league, teams play their strategies. No LLM is called and no strategy c

## 星数曲线

```mermaid
xychart-beta
    title "gangtao/AgentPitch 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-02"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-04 29 → 2027-01-02 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `87d94169d761` · [字段定义](../../DATASET.md)*
