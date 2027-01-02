# davidalami/VulnMapAI

⭐ 33 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/davidalami/VulnMapAI) · 个人维护

**用 LLM 把 nmap 扫描结果整理成可读漏洞报告的渗透测试助手**

将 nmap 网络扫描与自托管（或任意 OpenAI 兼容）LLM 结合的工具：自动发现主机与服务、查询 OSV/NVD/GitHub Advisory 生成带出处 CVE 佐证、对 Metasploit 模块做候选排序、按需执行模块并生成报告。所有操作通过浏览器完成（CLI 版已停更，末版为 cli-final-v1）。无 AI key 时扫描仍可运行，只有摘要与对话需要模型。默认单用户模式，访问由 local/network 模式保护。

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

- 漏洞命名须以公开 advisory 查询（OSV/NVD/GitHub）返回为前提并附 URL
- Metasploit 候选模块经决策模型排序，执行始终需逐项确认
- 无 AI key 也可完成扫描，仅报告摘要与 Chat 需要 LLM
- 提供基于图的可评估工作区 Engage，支持运行对比与快照报告

## 适用场景

- 对授权目标做自动化漏洞扫描并生成可读报告
- 为发现的服务筛选并验证可能的 Metasploit 模块
- 对两次扫描结果做差异比较以跟踪暴露面变化

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2: VulnMapAI combines the power of nmap’s detailed network scanning with the natural language processing capabilities o
> L5: - **Automated Network Scanning:** Uses Nmap for automated discovery and scanning of systems.
> L45: VulnMapAI talks to an **OpenAI-compatible Chat Completions endpoint**, so you can point it at any self-hosted model

## 星数曲线

```mermaid
xychart-beta
    title "davidalami/VulnMapAI 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-25", "2027-01-02"]
    y-axis "stars" 32 --> 35
    line [34, 33, 33]
```

2026-12-03 34 → 2027-01-02 33（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `7a9924458441` · [字段定义](../../DATASET.md)*
