# davidalami/VulnMapAI

⭐ 34 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/davidalami/VulnMapAI) · 个人维护

**结合 nmap 扫描与 LLM 生成漏洞报告的安全评估工具**

以 nmap 做自动化网络发现与扫描，通过 OpenAI 兼容的 Chat Completions 端点（可指向自托管模型服务器）生成漏洞报告。报告写入前先对 OSV、NVD、GitHub advisory API 做查询，模型仅在查询命中时才给出 CVE 并附记录 URL。利用建议由 Baseten 决策模型排序，执行需 --authorize-module 且限版本确认的白名单模块。依赖 Metasploit 框架与 Nmap，提供 Docker 镜像与源码两种运行方式，支持交互式命令与 coding agent 接入。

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

- nmap 扫描 + OpenAI 兼容 LLM 端点生成漏洞报告
- OSV/NVD/GitHub advisory 查询作为 CVE 依据并附 URL
- Baseten 决策模型对 exploit 模块排序，执行需显式授权
- 支持 Claude Code/Cursor/Codex 等 coding agent 经 npx skills 调用

## 适用场景

- 对 HackTheBox/TryHackMe 靶机做扫描并生成易读的漏洞报告
- 授权执行版本确认的 exploit 模块验证漏洞
- 从 coding agent 中直接发起批量扫描或交互式评估

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2: VulnMapAI combines the power of nmap’s detailed network scanning with the natural language processing capabilities o
> L24: VulnMapAI talks to an **OpenAI-compatible Chat Completions endpoint**, so you can point it at any self-hosted model
> L35: Before the model writes a report, VulnMapAI looks up the service against public advisory sources. The model is told

## 星数曲线

```mermaid
xychart-beta
    title "davidalami/VulnMapAI 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-20 34 → 2026-12-19 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `02a4396b4274` · [字段定义](../../DATASET.md)*
