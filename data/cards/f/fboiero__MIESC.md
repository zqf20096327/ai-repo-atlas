# fboiero/MIESC

⭐ 13 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/fboiero/MIESC) · [官网](https://fboiero.github.io/MIESC/) · 个人维护

**为以太坊智能合约提供多层安全审计与修复建议的 CLI 工具**

MIESC 是一个命令行智能合约安全审计工具，整合 13 个外部安全工具、6 个 LLM 分析模块与 16 个内置分析器，按 9 层防御技术（静态分析、动态测试、符号执行等）运行，输出去重后的统一报告。支持漏洞自动修补（fix/remediate）、SMT 验证、MiCA/DORA 合规映射与 PDF 审计报告，可通过 PyPI、GitHub Action 或 Docker 使用。EVM 路径为生产就绪核心，多链与 ZK 模块标注为实验性；Certora 需要 API key，其余工具开源；LLM 模块经本地 Ollama 运行，无 LLM 也能完成静态审计流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令编排 Slither/Aderyn/Solhint 等 13 个外部工具并去重汇总
- 贝叶斯多工具一致性置信度打分与召回优先的误报过滤（上下文守卫仅标记不丢弃）
- 生成可复制粘贴的 Solidity 补丁并支持重扫描与 SMT 验证
- GitHub Action 集成，结果进入 Security 标签页与 PR 评论

## 适用场景

- 发布前对 Solidity/Vyper 合约做预审计分诊扫描
- CI/CD 中对每次 push 或 PR 自动运行合约安全检查
- 将扫描结果映射到 MiCA/DORA/ISO 27001 合规要求并生成审计报告
- 复现论文基准数据用于安全检测研究

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L60: Want the full 9-layer analysis with AI correlation?
> L175: |**LLM analysis modules**|6|SmartLLM, GPTScan, PropertyGPT (via local Ollama)|
> L223: Requirements: Python 3.12+. Slither installs automatically. Other tools are optional — MIESC uses whatever is avai

## 星数曲线

```mermaid
xychart-beta
    title "fboiero/MIESC 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `a5461744dc12` · [字段定义](../../DATASET.md)*
