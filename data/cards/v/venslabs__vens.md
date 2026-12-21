# venslabs/vens

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/venslabs/vens) · [官网](https://venslabs.github.io/vens/) · 组织维护

**按自申报环境上下文为 Trivy/Grype 漏洞重评级并生成 VEX 的 CLI**

vens 读取 Trivy 或 Grype 扫描报告与用户的 config.yaml，基于 OWASP Risk Rating 的 16 个因子（其中最多 7 个由 LLM 从固定选项中选取，其余在代码中计算）为每个 CVE 重算严重度，输出 CycloneDX VEX 文件，供 CI 门禁失败构建、Dependency-Track 5.1+ 与 DefectDojo 使用，另提供可选 CDXA 审计记录。以 Go 编写的 CLI 分发，可安装为 Trivy 插件或通过 GitHub Actions 使用；不检查漏洞可达性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Trivy/Grype 报告，按用户声明的暴露面、数据敏感度与业务关键性重评级
- OWASP Risk Rating 16 因子评分，LLM 选定部分因子、代码计算严重度
- 输出 CycloneDX VEX，可接入 CI 门禁、Dependency-Track、DefectDojo
- 支持 Trivy 插件方式安装与 GitHub Actions 集成

## 适用场景

- 为 CVE 积压清单按自身业务上下文排序修复优先级
- 在 CI 中对超阈值漏洞的构建进行门禁拦截
- 把自算严重度同步进 Dependency-Track 或 DefectDojo 工作流

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12:  vens reads a Trivy or Grype scan report and your config.yaml. An LLM picks fixed answers on up to 7 of the 16 OWAS
> L46: Scan, then rate. OpenAI is shown; for Anthropic, Google AI or local Ollama, pass `--llm` and that provider's variab

## 星数曲线

```mermaid
xychart-beta
    title "venslabs/vens 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-21"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-22 24 → 2026-12-21 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c043c995a8aa` · [字段定义](../../DATASET.md)*
