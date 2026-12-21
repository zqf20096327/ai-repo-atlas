# davidalami/VulnMapAI

⭐ 34 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/davidalami/VulnMapAI) · 个人维护

**给安全测试者：用 nmap+LLM 生成漏洞报告**

以 Python 脚本与 Docker 镜像运行的渗透测试辅助工具：用 Nmap 自动发现与扫描主机，将服务与版本信息连同 OSV/NVD/GitHub 公告 API 的检索证据交给 OpenAI 兼容端点的 LLM 生成漏洞报告；Metasploit 模块经 Baseten 决策模型排序后仅作为候选展示，需 --authorize-module 且版本确认才执行。报告通过 localhost:1337 查看或以文件输出。需自备 LLM 端点与 .env 配置，NVD 无 key 时限速 5 次/30 秒。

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

- Nmap 扫描结果与公告检索证据结合，LLM 生成带 CVE 引用的报告
- 支持任意 OpenAI 兼容端点（vLLM/Ollama/LocalAI/LM Studio 或 OpenAI）
- Metasploit 模块候选排序与两阶段授权执行（--authorize-module）
- 提供交互式自然语言指令循环与 coding agent 技能（npx skills add）

## 适用场景

- 对 HackTheBox/TryHackMe 靶机做扫描并生成可读漏洞报告
- 批量扫描 IP/CIDR 并按端口沉淀公告记录到 run.json
- 在 Claude Code/Cursor 中以技能形式调用扫描流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2: VulnMapAI combines the power of nmap’s detailed network scanning with the natural language processing capabilities o
> L7: - **Report Generation:** Creates comprehensive reports based on discovery and suggested exploits.
> L24: VulnMapAI talks to an **OpenAI-compatible Chat Completions endpoint**, so you can point it at any self-hosted model

## 星数曲线

```mermaid
xychart-beta
    title "davidalami/VulnMapAI 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-22 34 → 2026-12-21 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e5a2062f4b80` · [字段定义](../../DATASET.md)*
