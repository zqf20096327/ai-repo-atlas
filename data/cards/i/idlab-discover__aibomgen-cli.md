# idlab-discover/aibomgen-cli

⭐ 15 · Go · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/idlab-discover/aibomgen-cli) · [官网](https://pkg.go.dev/github.com/idlab-discover/aibomgen-cli) · 组织维护

**为开发/安全团队扫描仓库生成 Hugging Face 模型 CycloneDX AIBOM**

Go 编写的命令行工具，扫描代码仓库中的 Hugging Face 模型与数据集引用，生成 CycloneDX 规范的 AI/ML Bill of Materials（JSON/XML，支持 spec 1.0–1.7）。命令覆盖 scan（目录内多语言文件检测模型导入）、generate（按模型 ID 生成交互式选择）、validate（schema/完整性/漏洞校验，strict 模式与退出码）、completeness（元数据完整度打分）、enrich（补全元数据）、vuln-scan（聚合 Cisco/ProtectAI/Pickle Scanner/VirusTotal/JFrog 的 HF 扫描结果并可回注 BOM）、merge（与 Syft/Trivy 生成的 SBOM 合并，标注 BETA）。面向需要管理 AI 供应链与模型物料清单的工程与安全场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- scan 覆盖 Python/YAML/JSON/Markdown/Shell/Dockerfile/JS-TS 文件中的模型引用检测
- vuln-scan 聚合 5 类 Hugging Face Hub 安全扫描器结果并可注入 BOM.Vulnerabilities
- validate 内嵌 CycloneDX JSON schema（1.2–1.7）离线校验，带 strict/min-score/退出码
- merge 支持与 Syft、Trivy 等来源的 SBOM 合并去重

## 适用场景

- 在 CI/CD 中为含模型调用的仓库自动生成 AIBOM
- 审计项目依赖的 Hugging Face 模型与数据集的漏洞报告
- 将 AI 组件合并进现有 SBOM 形成统一物料清单
- 校验与补全已有 AIBOM 的元数据完整度

## 场景标签

 · 领域:开发工具/AI 供应链安全

## 证据(README 行号)

> L13: Go CLI tool that scans a repository for **Hugging Face model and dataset usage** and emits a **CycloneDX AI Bill of
> L17: This repository is part of the broader AIBoMGen ecosystem for generating, analyzing, and validating AI/ML Bills of 

## 星数曲线

```mermaid
xychart-beta
    title "idlab-discover/aibomgen-cli 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-18", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `6feddb74e60f` · [字段定义](../../DATASET.md)*
