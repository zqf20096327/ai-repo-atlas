# itsmesherry/claude-audit

⭐ 17 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/itsmesherry/claude-audit) · [官网](https://www.npmjs.com/package/claude-audit) · 个人维护

**面向开发者的命令行代码审计工具，静态规则加可选 Claude 深查**

以 CLI 与 GitHub Action 形式提供的代码审计工具：--static 模式用正则规则在本地毫秒级检查硬编码密钥、SQL 拼接、弱哈希等安全问题与依赖、质量、测试项；提供 API key 后进入 agentic 模式，Claude 通过七个只读工具自主调查代码并引用依据，另有 --fast 单次调用模式。输出终端/Markdown/HTML/JSON/SARIF 报告，密钥一律脱敏，路径限制与预算上限控制 AI 行为。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静态模式离线运行、无 API key 且数据不出本机
- agentic 模式下 Claude 使用固定只读工具集并记录 agent-trace.jsonl
- 凭据文件（.env/.ssh/.aws 等）永不读取，报告统一脱敏
- 提供 GitHub Action，输出 SARIF 并可接入 code-scanning 告警

## 适用场景

- 提交前本地快速检查项目中的硬编码密钥与常见安全漏洞
- 在 CI 中对关键发现设置失败门槛并生成 PR 内联告警
- 对代码库获取带代码引用的 AI 第二意见审查

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L3:  A command-line code auditor: fast static checks,
> L37: |Agentic|the default with an API key|Claude gets read-only tools (list files, search, read a file) and decides what

## 星数曲线

```mermaid
xychart-beta
    title "itsmesherry/claude-audit 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-02 16 → 2026-12-31 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `95dc0ffdd192` · [字段定义](../../DATASET.md)*
