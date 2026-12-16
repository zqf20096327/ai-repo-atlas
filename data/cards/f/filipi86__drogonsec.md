# filipi86/drogonsec

⭐ 225 · Go · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/filipi86/drogonsec) · [官网](https://cross-intel.com/opensource/drogonsec) · 组织维护

**面向开发者与 CI/CD 的开源安全扫描器，含 AI 修复建议**

以 Go 编写的命令行安全扫描器，集成四个引擎：SAST（20+ 语言）、SCA（读取 lockfile/已安装依赖树/包管理器缓存做全传递依赖分析）、密钥泄露检测（50+ 模式）、IaC 配置检查（Terraform/Kubernetes）。发现项映射 OWASP Top 10:2025、CWE、CVSS 3.1，输出文本/JSON/SARIF/CycloneDX SBOM 格式。AI 部分为漏洞修复建议：默认经 Ollama 本地运行（推荐 DeepSeek Coder），也支持 Anthropic 云端 API 与任意 OpenAI 兼容端点；AI 客户端含禁重定向、HTTPS 强制、HMAC 缓存校验等防护。扫描离线进行，无网络请求。Apache 2.0 许可，由 CROSS-INTEL 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四引擎合一：SAST、SCA 全传递树、密钥检测、IaC 检查
- AI 修复建议支持 Ollama 本地、Anthropic 云端与自定义 OpenAI 兼容端点
- SCA 按 lockfile/已安装树/包管理器缓存解析完整依赖路径
- 输出 SARIF 与 CycloneDX SBOM（含依赖图），覆盖 OWASP Top 10:2025

## 适用场景

- 在 CI/CD 流水线中对代码库做 SAST 与依赖漏洞扫描
- 检测仓库中硬编码的云平台密钥与令牌
- 导出 CycloneDX SBOM 供 Grype/Trivy/Dependency-Track 消费
- 离线环境下用本地模型生成漏洞修复建议

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L21: > An open-source, comprehensive security scanner combining SAST, SCA, and secret detection aligned with OWASP Top 1
> L53: |**SAST**|Static Application Security Testing for 20+ languages|
> L208: DrogonSec includes AI-powered remediation, providing intelligent, context-aware fixes for detected vulnerabilities

## 星数曲线

```mermaid
xychart-beta
    title "filipi86/drogonsec 星数(近 9 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-16"]
    y-axis "stars" 219 --> 226
    line [220, 221, 222, 223, 224, 223, 224, 225, 225]
```

2026-11-17 220 → 2026-12-16 225（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8e3ca5467df3` · [字段定义](../../DATASET.md)*
