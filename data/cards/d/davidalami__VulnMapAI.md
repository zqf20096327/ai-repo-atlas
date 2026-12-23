# davidalami/VulnMapAI

⭐ 34 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/davidalami/VulnMapAI) · 个人维护

**结合 nmap 扫描与 LLM 生成漏洞报告的安全工具**

VulnMapAI 将 nmap 网络扫描与自托管或任意 OpenAI 兼容 LLM 端点结合，生成可读的漏洞报告。流程为：nmap 自动发现主机与服务，经 OSV/NVD/GitHub Advisory 查询佐证 CVE，用 Baseten 决策模型对 Metasploit 模块候选排序；默认仅扫描排序，需 --authorize-module 显式授权才执行利用模块。提供 Docker 镜像与源码克隆两种运行方式，支持交互式对话式扫描，面向安全测试者与开发者，定位 HackTheBox/TryHackMe 等授权靶场环境。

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

- nmap 自动扫描结果与 NVD/OSV 顾问查询联合生成带出处的报告
- Baseten 决策模型对 Metasploit 模块排序，执行前需 --authorize-module 显式授权
- 支持 vLLM/Ollama/LocalAI/LM Studio 等 OpenAI 兼容自托管端点
- 交互模式支持自然语言指令（attack> 提示符）

## 适用场景

- 对 HackTheBox/TryHackMe 靶机生成漏洞报告
- 在授权测试中对 IP/CIDR 批量扫描并排序利用候选
- 通过 coding agent 自动运行扫描流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2: VulnMapAI combines the power of nmap’s detailed network scanning with the natural language processing capabilities o
> L24: VulnMapAI talks to an **OpenAI-compatible Chat Completions endpoint**, so you can point it at any self-hosted model
> L5: - **Automated Network Scanning:** Uses Nmap for automated discovery and scanning of systems.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a5063c3bcb2b` · [字段定义](../../DATASET.md)*
