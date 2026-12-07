# kac89/vulnrepo

⭐ 589 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/kac89/vulnrepo) · [官网](https://vulnrepo.com) · 个人维护

**面向安全人员的端到端加密漏洞报告生成与管理工具**

客户端运行的隐私优先漏洞报告管理器：数据在浏览器内用 PBKDF2+AES-256-GCM 加密后存入 IndexedDB，默认不经服务器。支持从 Burp、Nmap、Nessus、OpenVAS、Bugcrowd、Trivy 等工具导入结果，提供 CVE/CWE/MITRE ATT&CK/PCI DSS 模板库、OWASP ASVS 检查清单、版本历史 diff、SARIF/Jira 导出及 TXT/HTML/DOCX 等多格式导出。可选自托管后端存储加密报告，可接入本地 Ollama 辅助撰写报告，支持离线安装为桌面/移动应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内 AES-256-GCM 加密存储，密钥仅驻内存并有自动锁定
- 支持 Nmap/Nessus/Burp/OpenVAS/Trivy/SARIF 等多种扫描器结果导入
- 报告版本快照与逐字段 diff、选择性恢复
- 可接入本地 Ollama 模型辅助报告撰写

## 适用场景

- 渗透测试后编写并交付客户漏洞报告
- 将多种扫描器导出的结果汇总到统一报告
- 在离线/隔离环境中管理漏洞记录
- 通过加密 HTML 报告安全分享给协作者

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: A client-side, privacy-first vulnerability report manager for security professionals. All data is encrypted and stor
> L37: - **AI / LLM integration** — connect a local Ollama model for AI-assisted report writing (see AI / LLM Integration)

## 星数曲线

```mermaid
xychart-beta
    title "kac89/vulnrepo 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-25", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 582 --> 591
    line [583, 585, 586, 585, 587, 588, 587, 588, 589, 590, 589, 589]
```

2026-11-07 583 → 2026-12-07 589（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c39d2c856ec2` · [字段定义](../../DATASET.md)*
