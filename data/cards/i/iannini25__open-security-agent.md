# iannini25/open-security-agent

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/iannini25/open-security-agent) · [官网](https://opensec.bernardoiannini.com/) · 个人维护

**给编码 AI agent 用的开源安全审查插件与 CLI 工具包**

面向授权渗透测试、防御与修复场景的网络安全工具包：以插件形式安装到 Claude Code、Codex、Cursor、Gemini CLI 等编码 agent，或作为本地 Python CLI 运行。内置 8 个审查角色（Red/Blue/Purple 等）与 98 篇英文安全知识条目（含 CWE 映射与哈希校验），支持 STRIDE 威胁建模清单、清单声明检查、SARIF/Wazuh/Suricata/Checkov/Gitleaks/OSV-Scanner 证据导入、修复复测与事件回放。核心依赖 Python 3.11+ 与 SQLite FTS5，无需账户或模型密钥即可试运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个可插拔审查角色覆盖发现、挑战证据、修复到复测的工作流
- 98 篇英文安全知识条目，可检索并带哈希验证与 CWE 映射
- 以原生插件形式安装到 9 个编码 agent（Claude Code/Codex/Cursor 等）
- 支持 Wazuh/Suricata/Checkov/Gitleaks/OSV-Scanner/SARIF/AWS 证据导入与规范化

## 适用场景

- 对代码变更做证据驱动的红队式安全审查
- 导入现有扫描器输出并对比修复前后报告
- 复测策略修复并核对检测覆盖情况
- 按英文关键词检索本地安全知识库条目

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: **An AI-powered cybersecurity toolkit for pentest-oriented review, defense, and remediation.** Give your coding agen
> L147: |Knowledge|98 technical notes in English across web, APIs, identity, data, cloud, containers, cryptography, AI/LLM

## 星数曲线

```mermaid
xychart-beta
    title "iannini25/open-security-agent 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 16
    line [4, 7, 9, 10, 11, 12, 14, 15, 15]
```

2026-12-06 4 → 2026-12-26 15（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `656d1220b7ae` · [字段定义](../../DATASET.md)*
