# davidalami/VulnMapAI

⭐ 34 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/davidalami/VulnMapAI) · 个人维护

**将 nmap 扫描与 LLM 结合生成漏洞报告的安全工具**

VulnMapAI 通过 nmap 自动发现与扫描目标系统，将 OpenAI 兼容端点（本地 vLLM/Ollama 等）的 LLM 用于生成漏洞报告；报告前先查 OSV/NVD/GitHub advisory 等公开来源作为证据，要求模型仅在查到记录时命名漏洞并附 URL。利用 Metasploit 搜索与验证漏洞，候选模块由 Baseten 决策模型排序，仅版本确认且白名单内的模块在显式 --authorize-module 后执行。提供交互式命令循环、报告 Web 页面与两次运行的差异对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- nmap 扫描 + LLM 生成带 advisory 出处（OSV/NVD/GitHub）的漏洞报告
- OpenAI 兼容端点接入，支持 vLLM、Ollama、LocalAI、LM Studio 等自托管服务
- Baseten 决策模型对 exploit 候选排序，执行需版本确认加白名单双重授权
- 交互模式（scan/find/list/run 指令）与 --serve 报告页面及两次运行差异对比

## 适用场景

- 对 HackTheBox/TryHackMe 靶机做端口扫描并生成可读漏洞报告
- 在授权测试中搜索并验证可用 exploit
- 用 coding agent（Claude Code 等）代替手工敲命令执行扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2: VulnMapAI combines the power of nmap’s detailed network scanning with the natural language processing capabilities o
> L5: - **Automated Network Scanning:** Uses Nmap for automated discovery and scanning of systems.
> L24: VulnMapAI talks to an **OpenAI-compatible Chat Completions endpoint**, so you can point it at any self-hosted model

## 星数曲线

```mermaid
xychart-beta
    title "davidalami/VulnMapAI 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-24 34 → 2026-12-23 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a12bfc2fa415` · [字段定义](../../DATASET.md)*
