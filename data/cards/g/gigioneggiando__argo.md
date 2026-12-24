# gigioneggiando/argo

⭐ 74 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/gigioneggiando/argo) · [官网](https://gigioneggiando.com/argo/) · 个人维护

**面向安全审计者的 LLM 驱动静态漏洞检测 CLI，指向仓库即出报告**

Argo 是一个 LLM 原生 SAST 命令行工具：将 LLM 作为分析员读取源码，对本地文件夹、私有或公开仓库生成可复核的漏洞报告。支持多后端（Claude Code、Codex、Gemini、Mistral，或经 Ollama/LM Studio/vLLM 的本地开源模型），含二阶段反诘模型、独立会话复核、可选 ASan PoC 与补丁验证。默认只读、检测为主、不自动提交；提供通用审计与 bug-bounty 分诊两种模式。免费路径需本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 作为分析员读源码，产出可复核漏洞报告，无需查询/规则包
- 第二模型反驳每条发现，独立会话从源码重新推导后才交付
- 多后端可选：Claude Code/Codex/Gemini/Mistral 或本地模型（Ollama/LM Studio/vLLM）
- 编排器层强制守卫：只读仓库、默认不接触在线主机、永不自动提交

## 适用场景

- 审计自己的私有或本地代码仓库
- 为有 safe harbor 的漏洞赏金项目做分诊
- 对开源项目做授权安全评审
- CTF 与安全研究场景的代码审计

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L51: Argo finds security vulnerabilities in **source code** by driving an LLM as the analyst — it reads
> L57: **Where it sits.** Argo is an **LLM-native SAST** — a complement and alternative to rule-based
> L77: - **Multi-backend, including fully free** — Claude Code, Codex, Gemini, Mistral (API or Vibe CLI), or

## 星数曲线

```mermaid
xychart-beta
    title "gigioneggiando/argo 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-12", "2026-12-15", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 65 --> 75
    line [66, 67, 68, 69, 70, 71, 72, 73, 74, 74]
```

2026-11-25 66 → 2026-12-24 74（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `61cc02078cdb` · [字段定义](../../DATASET.md)*
