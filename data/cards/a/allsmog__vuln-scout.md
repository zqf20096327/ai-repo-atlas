# allsmog/vuln-scout

⭐ 27 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/allsmog/vuln-scout) · 个人维护

**Claude Code 白盒安全审计插件：本地扫描、STRIDE 建模与 CI 卡点**

以 Claude Code 插件形式运行的白盒安全审计工具：离线 quick 扫描内置规则，生成带稳定键的 findings.json 与 SARIF/Markdown/HTML/PR 评论报告，支持抑制标记与 CI --fail-on 门禁；可选接入 Joern、CodeQL、Slither、Trivy、Checkov 深度分析器（beta）与 CodeGraph 符号检索 sidecar。提供 15 个 slash 命令、35 个自动激活技能、本地 stdio MCP 服务器，以及导出结构化工具的 npm 包（Kuzushi）。需 Python 3.9+ 与 Semgrep。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线 quick 扫描：内置规则、无需远程服务，输出 SARIF/HTML 等多种报告
- 15 个 Claude Code slash 命令，覆盖全量审计、finding 验证、diff 审查等流程
- 内置 stdio MCP 服务器，供任意 MCP 主机调用扫描/报告/Joern CPG 工具
- STRIDE 威胁建模与 source-to-sink 数据流追踪命令（beta）

## 适用场景

- 在 Claude Code 里对代码仓库做本地白盒安全审计
- 在 CI 中用 fail-on 门禁拦截新增高危 finding
- 为 Android 反编译产物做移动端安全审计
- 通过 MCP 让其他 AI 宿主直接调用扫描与报告能力

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L5:  Claude Code plugin for local white-box security review with Semgrep, optional CodeQL and Joern analysis, SARIF repo
> L12: VulnScout's stable promise is an offline quick scan, shared `findings.json` with stable keys and hotspot-aware find
> L79: |Joern, CodeQL, Slither, Trivy, Checkov deep analyzers|Beta when installed|

## 星数曲线

```mermaid
xychart-beta
    title "allsmog/vuln-scout 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-12"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-30 26 → 2026-12-12 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `5a2d22015139` · [字段定义](../../DATASET.md)*
