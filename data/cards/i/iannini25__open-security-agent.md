# iannini25/open-security-agent

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/iannini25/open-security-agent) · [官网](https://opensec.bernardoiannini.com/) · 个人维护

**为开发者与编码 Agent 提供代码安全静态评估与修复报告**

以 CLI 和编码 Agent 插件形式发布的开源安全评估工具：一条 `assess` 命令在声明范围内运行多个静态分析器（route-audit、taint-slice、crypto-inventory、Kubernetes 清单、Dockerfile、Compose、nginx 配置、AI-agent 技能与 MCP 配置、Sigma 规则等），输出自包含 HTML/PDF 的发现报告与修复报告，支持英语与葡萄牙语、外部扫描器结果导入（Trivy、Semgrep 等）、异常豁免与基于回归测试的修复验证。分析只读取本地文件、不运行被审代码。可通过 uvx/pip 安装，并作为插件装入 Claude Code、Codex、Cursor、Gemini CLI 等编码 Agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次运行 9 个静态分析器，覆盖访问控制、注入、密钥、后量子迁移与 Kubernetes 配置
- 输出自包含 HTML/PDF 报告，支持英/葡双语，离线打开且无网络请求
- 可作为插件装入 Claude Code、Codex、Cursor、Windsurf、GitHub Copilot、Gemini CLI 等编码 Agent
- 内置 11 个技能、164 条笔记与本地 MCP server（33 个工具），提供红/蓝/紫等 8 种审查角色

## 适用场景

- 上线前对生产变更做安全评估并留存审查记录
- 跟踪修复率与未关闭发现的修复报告
- 审计 AI-agent 技能、MCP 配置与 Agent harness 配置中的风险
- 把已有的 Trivy/Semgrep 等扫描器结果汇总到统一报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: Open Security Agent helps developers and coding agents review security changes from design through deployment. Star
> L58: `assess` runs these analyzers in one pass:
> L95: The checkout contains 11 skills and 164 notes across 23 domains. The local MCP server exposes 33 tools. The standar

## 星数曲线

```mermaid
xychart-beta
    title "iannini25/open-security-agent 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-31"]
    y-axis "stars" 3 --> 16
    line [4, 7, 9, 10, 11, 12, 14, 15, 15]
```

2026-12-06 4 → 2026-12-31 15（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `fdbbc9a02871` · [字段定义](../../DATASET.md)*
