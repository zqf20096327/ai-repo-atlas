# davidalami/VulnMapAI

⭐ 33 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/davidalami/VulnMapAI) · 个人维护

**给渗透测试者的 nmap+LLM 漏洞扫描与报告工具**

将 nmap 网络扫描与自托管或 OpenAI 兼容的 LLM 结合的安全工具：自动扫描目标系统，按 OSV/NVD/GitHub 公告源核验漏洞并附带来源 URL，用决策模型对 Metasploit 模块做候选排序，生成带公告引用的报告；默认只发现不执行，利用模块需显式授权。面向 HackTheBox/TryHackMe 练习者与安全测试人员，提供 Docker 镜像、交互式命令行、报告查看页面及供编码 agent 调用的 skill。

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

- LLM 报告仅在公告查询命中时命名漏洞并附来源 URL
- Baseten 决策模型对 Metasploit 模块候选排序，失败时回退本地打分
- Discover/Authorize 两段式：模块执行需 --authorize-module 显式授权
- 支持交互式自然语言驱动扫描，并提供 Claude Code/Cursor/Codex 可用的 skill

## 适用场景

- 对 HackTheBox/TryHackMe 靶机自动扫描并生成可读漏洞报告
- 对内网网段批量扫描并对比两次运行的端口与版本变化
- 通过编码 agent 在仓库中触发批量扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2: VulnMapAI combines the power of nmap’s detailed network scanning with the natural language processing capabilities o
> L24: VulnMapAI talks to an **OpenAI-compatible Chat Completions endpoint**, so you can point it at any self-hosted model
> L8: - **Metasploit Integration:** Integrates with Metasploit for searching and verifying exploits.

## 星数曲线

```mermaid
xychart-beta
    title "davidalami/VulnMapAI 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 32 --> 35
    line [34, 33, 33]
```

2026-11-27 34 → 2026-12-26 33（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6eed653a1dc2` · [字段定义](../../DATASET.md)*
