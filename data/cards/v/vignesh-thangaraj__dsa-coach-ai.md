# vignesh-thangaraj/dsa-coach-ai

⭐ 3 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/vignesh-thangaraj/dsa-coach-ai) · 个人维护

**自托管 DSA 练习平台，带苏格拉底式 AI 导师与多语言判题器**

基于 ryan-w-c/coding-practice-ai (MIT) 扩展的自托管编程面试训练平台：按模式组织的 100+ 题目（NeetCode-150 加扩展课程）、真实运行代码的多语言判题器（TypeScript/Python/Java，含生成式隐藏测试与双预言机交叉校验）、SQLite 持久化 Run/Submit 快照、间隔重复掌握度追踪。AI 导师通过 LangChain 自适应客户端接入任意 LLM 供应商，以提示/讲解等方式引导而非直接给答案。部署走 Docker Compose，支持 ARM64/树莓派，用 APP_ACCESS_KEY 做单人访问控制；README 明确代码执行无 OS 级沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多语言判题器实际运行用户代码，含隐藏生成测试与双预言机交叉校验
- Provider 无关的 LangChain 客户端，预置 OpenAI/Anthropic/Gemini/Ollama 等十余种及任意兼容端点
- Run/Submit 快照持久化至 SQLite 并自动恢复，间隔重复安排复习
- Docker Compose 一键部署，支持 Raspberry Pi / ARM64

## 适用场景

- 自托管一套按模式练习的算法面试训练环境
- 用本地 Ollama/LM Studio 模型做离线 AI 答疑
- 通过间隔重复追踪安排每日刷题与复习

## 场景标签

 · 领域:开发者工具/教育

## 证据(README 行号)

> L3: An adaptive, self-hosted coding-interview trainer: pattern-based practice problems, a real multi-language judge (**T
> L25: - **Provider-agnostic AI Tutor** — Adaptive LangChain-backed client that works with **OpenAI**, **Anthropic**, **Go
> L29: - **Self-hosted & access-key gated** — Ready for Docker Compose (including Raspberry Pi / ARM64) with `APP_ACCESS_K

## 星数曲线

```mermaid
xychart-beta
    title "vignesh-thangaraj/dsa-coach-ai 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `35e562d848ca` · [字段定义](../../DATASET.md)*
