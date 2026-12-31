# venslabs/vens

⭐ 31 · Go · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/venslabs/vens) · [官网](https://venslabs.github.io/vens/) · 组织维护

**按自声明业务上下文用 OWASP 重评 CVE 优先级的 CLI 工具**

读取 Trivy 或 Grype 的扫描报告与用户的 config.yaml，基于 OWASP Risk Rating 的 16 个因子重新评定 CVE 严重度；LLM 负责在最多 7 个因子上给出固定选项，严重度由代码计算，输出 CycloneDX VEX 文件，可被 CI 门禁用于阻断构建、被 Dependency-Track 5.1+ 与 DefectDojo 消费，并可选生成 CDXA 审计记录。以 Go CLI 提供，可安装为 Trivy 插件，提供 GitHub Actions 与 GitLab CI 集成。不检查可达性。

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

- 读取 Trivy/Grype 报告，按用户声明的暴露面、数据敏感度与业务关键性重评 CVE
- LLM 在最多 7 个 OWASP 因子上作答，严重度计算在代码中完成
- 输出 CycloneDX VEX，支持 CI 门禁、Dependency-Track 与 DefectDojo 消费
- 可安装为 Trivy 插件（trivy vens）运行

## 适用场景

- 在 CI 流水线中按业务上下文阻断高危漏洞构建
- 为同一 CVE 在内部系统与面向公众系统间区分优先级
- 把重评结果导入 Dependency-Track 或 DefectDojo 做漏洞管理

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: vens re-rates the CVEs Trivy or Grype finds against the system you describe, with OWASP Risk Rating. It writes the 
> L12:  vens reads a Trivy or Grype scan report and your config.yaml. An LLM picks fixed answers on up to 7 of the 16 OWAS

## 星数曲线

```mermaid
xychart-beta
    title "venslabs/vens 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 25 --> 32
    line [26, 27, 28, 30, 31, 31]
```

2026-12-02 26 → 2026-12-31 31（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fa03084b0e31` · [字段定义](../../DATASET.md)*
