# 0x3e4/hecate

⭐ 14 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/0x3e4/hecate) · [官网](https://hecate.pw) · 个人维护

**自托管漏洞管理平台：聚合CVE库、SCA扫描、SBOM/VEX与供应链恶意软件检测**

自托管漏洞管理平台：从 NVD、EUVD、OSV、GHSA、KEV 等 9 个数据源聚合漏洞公告并归一为统一文档模式，通过 REST API 与 React 前端提供检索（DQL、受影响版本范围查询）、统计与通知（Apprise）。附带扫描器 sidecar 对容器镜像和源码仓库运行 Trivy、Grype、Semgrep 等 11 个扫描器，覆盖 SCA、SBOM/VEX、来源验证与供应链恶意软件检测。核心功能无需 AI 与 API key；配置 Ollama/vLLM/LM Studio 等本地模型或 OpenAI/Anthropic/Gemini 后才启用分析叙述与分诊文本。内置 53 工具的 MCP 服务器与 OIDC 登录。安装仅提供 Docker Compose 路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聚合 9 个漏洞数据源并归一为统一 schema，含 CERT/厂商/社区公告 feed 与两路漏洞利用信号
- 11 个扫描器 sidecar：Trivy、Grype、Syft、OSV Scanner、Semgrep、TruffleHog、govulncheck 等
- 供应链恶意软件检测：35 条启发式规则加 OSV MAL-* 持续 watcher
- AI 分析默认关闭，支持本地模型（Ollama/vLLM/LM Studio）或云厂商，含 MCP 服务器（53 工具）

## 适用场景

- 企业内部自托管 CVE 数据库并检索受影响版本范围
- 对容器镜像和源码仓库做 SCA 扫描与 SBOM/VEX 管理
- 检测 npm/PyPI 等生态的供应链恶意包
- 通过 MCP 让 AI 助手查询漏洞数据与扫描结果

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: Hecate ingests **9 vulnerability data sources** (EUVD, NVD, CISA KEV, GHSA, OSV, CIRCL, CPE, CWE, CAPEC) plus CERT, 
> L12: > **Works without AI.** Every core feature runs without an API key: the catalogue and its search, SCA scanning, SBO

## 星数曲线

```mermaid
xychart-beta
    title "0x3e4/hecate 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-13", "2026-12-16", "2026-12-27", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9b926a03993b` · [字段定义](../../DATASET.md)*
