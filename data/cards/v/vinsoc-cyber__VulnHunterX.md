# vinsoc-cyber/VulnHunterX

⭐ 18 · Python · NOASSERTION · 推送 2026-11-22 · [GitHub](https://github.com/vinsoc-cyber/VulnHunterX) · 组织维护

**静态分析漏洞发现的 LLM 复核框架**

面向安全审计者的 Python 框架，将静态扫描工具的发现与仓库上下文结合，通过 prepare→analyze→verify→report 流水线用 LLM 对漏洞发现做复核判定，输出 JSON verdicts 与 Markdown 报告。CLI 提供 prepare/analyze/verify/report 子命令，也暴露 Python API（VerificationEngine 处理 SARIF 文件）。验证环节将代码摘录发送到配置的 LLM 提供方，支持越南语报告翻译；要求 Python 3.12/3.13，CodeQL、Semgrep 或 OpenGrep 作为外部依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- prepare→analyze→verify→report 四阶段流水线，输出 JSON verdicts 与 Markdown 报告
- 支持 CodeQL、Semgrep、OpenGrep 三种扫描工具，Python API 可直接验证 SARIF 文件
- LLM 复核通过环境变量配置提供方与模型，支持 Ollama Cloud 与越南语报告翻译

## 适用场景

- 对静态扫描产出的漏洞告警做 LLM 复核，减少误报
- 批量验证授权检查的 Python 项目仓库的扫描结果
- 通过 Python API 在自定义流程中验证 SARIF 扫描输出

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L3: VulnHunterX combines static analysis findings with repository context and guided verification. It produces JSON verd
> L30: For verification, configure a provider and model using environment variables. For example, set `LLM_PROVIDER=openai

## 星数曲线

```mermaid
xychart-beta
    title "vinsoc-cyber/VulnHunterX 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-21"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-22 17 → 2026-12-21 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0b09164a5801` · [字段定义](../../DATASET.md)*
