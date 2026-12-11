# filipi86/drogonsec

⭐ 225 · Go · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/filipi86/drogonsec) · [官网](https://cross-intel.com/opensource/drogonsec) · 组织维护

**面向开发者与 CI/CD 的开源安全扫描器，附 AI 修复建议**

Go 编写的命令行安全扫描器，整合 SAST（20+ 语言）、SCA（读取 lockfile 与安装树的全量传递依赖）、密钥检测（50+ 模式）与 IaC 配置检查（Terraform/Kubernetes），对齐 OWASP Top 10:2025 并映射 CWE/CVSS，输出文本、JSON、SARIF 与 CycloneDX SBOM。可选 AI 修复模块：默认推荐本地 Ollama + DeepSeek Coder，也支持云 API 与任意 OpenAI 兼容端点；AI 客户端含 HTTPS 强制、缓存 HMAC 校验等防护。无网络也可运行依赖解析。安装支持 go install、源码 make 与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SAST/SCA/密钥检测/IaC 四引擎，覆盖 OWASP Top 10:2025 全部 10 类
- SCA 读取 lockfile 与安装树，输出完整传递依赖路径
- 输出 SARIF 2.1 与 CycloneDX 1.5 SBOM，供 GitHub、Grype、Trivy 等消费
- AI 修复支持本地 Ollama、云 API 与任意 OpenAI 兼容端点

## 适用场景

- 在 CI/CD 流水线中对代码库做安全扫描并上报 SARIF
- 扫描依赖的完整传递树，定位需修复的依赖包
- 离线/隔离环境下解析 Maven、Go、Dart 依赖并生成 SBOM
- 用本地模型为检测到的漏洞生成修复建议

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: > An open-source, comprehensive security scanner combining SAST, SCA, and secret detection aligned with OWASP Top 1
> L57: |**AI**|AI-powered remediation — Ollama (local/free) or cloud providers|
> L206: ## AI-Powered Remediation

## 星数曲线

```mermaid
xychart-beta
    title "filipi86/drogonsec 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 218 --> 226
    line [219, 220, 221, 222, 223, 224, 223, 224, 225, 225]
```

2026-11-12 219 → 2026-12-11 225（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cfda41352c40` · [字段定义](../../DATASET.md)*
