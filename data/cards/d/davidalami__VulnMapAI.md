# davidalami/VulnMapAI

⭐ 34 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/davidalami/VulnMapAI) · 个人维护

**为渗透测试者生成可读漏洞报告的 nmap+LLM 工具**

VulnMapAI 将 nmap 网络扫描与 OpenAI 兼容的 LLM 端点结合，对目标主机自动发现与服务扫描后，基于服务与版本给出潜在利用建议并生成漏洞报告，报告通过本地 Web 端口访问。集成 Metasploit 进行利用搜索与验证；主动利用为 opt-in，仅执行版本确认且在允许清单内的模块。面向 HackTheBox/TryHackMe 练习者与开发者，依赖 Python、Nmap、Metasploit，亦提供 Docker 镜像运行方式。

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

- nmap 自动扫描 + LLM 生成漏洞报告
- Metasploit 集成进行利用搜索与验证
- 主动利用 opt-in：仅执行版本确认且 allowlist 内模块
- 指向任意 OpenAI 兼容端点（vLLM/Ollama/LocalAI/LM Studio）

## 适用场景

- 对 HackTheBox/TryHackMe 靶机生成漏洞报告
- 扫描内网主机并获取可读的利用建议
- 配合 Metasploit 验证候选利用模块

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2: VulnMapAI combines the power of nmap’s detailed network scanning with the natural language processing capabilities o
> L5: - **Automated Network Scanning:** Uses Nmap for automated discovery and scanning of systems.
> L7: - **Report Generation:** Creates comprehensive reports based on discovery and suggested exploits.

## 星数曲线

```mermaid
xychart-beta
    title "davidalami/VulnMapAI 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-09"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-20 34 → 2026-12-09 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2ae797e90fb5` · [字段定义](../../DATASET.md)*
