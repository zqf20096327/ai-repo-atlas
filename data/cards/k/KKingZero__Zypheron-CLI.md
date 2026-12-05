# KKingZero/Zypheron-CLI

⭐ 174 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/KKingZero/Zypheron-CLI) · [官网](https://zypheron.net/cli) · 个人维护

**面向授权安全测试的本地优先 CLI，集成 AI 辅助工作流**

用 Go 编写的安全测试命令行工具，覆盖侦察、扫描、模糊测试、AD 枚举、云安全和漏洞利用等环节，漏洞利用步骤需操作员批准且默认安全模式。另含可选的 Python AI 运行时，提供对话、扫描结果分析与侦察规划，支持多家托管模型与本地 Ollama。会话与数据存于 ~/.zypheron，可调用系统中已安装的 nmap、nuclei 等外部扫描器。项目自称 OSS 候选版本，apt/brew 等公共软件源尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- scan 命令封装 nmap/masscan/nikto/nuclei，recon 可用 AI 规划（--no-ai 可跳过）
- AI 运行时支持 Claude、OpenAI、Gemini、DeepSeek、Grok、Kimi、Ollama 多家提供方
- exploit 默认 safe-mode，AD 与利用步骤需操作员批准
- 提供 TUI、本地 FastAPI API 服务与桌面配对登录

## 适用场景

- 在授权渗透测试中统一编排扫描与侦察工具
- 接入 DevSecOps 流水线执行安全检测
- 通过对话与 AI 分析辅助制定测试思路
- 在 Kali 类环境下做 AD 枚举与 C2 操作

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: A local-first security CLI for **authorized** work: recon, scanning, and AI-assisted operator workflows.
> L37: **AI runtime** (`zypheron-ai/`)
> L39: Python 3.9+. Chat, scan analysis, recon planning. Providers: Claude, OpenAI, Gemini, DeepSeek, Grok, Kimi, Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "KKingZero/Zypheron-CLI 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-27", "2026-11-30", "2026-12-05"]
    y-axis "stars" 173 --> 177
    line [175, 176, 175, 174, 175, 174, 174]
```

2026-11-02 175 → 2026-12-05 174（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `83c194dfba7e` · [字段定义](../../DATASET.md)*
