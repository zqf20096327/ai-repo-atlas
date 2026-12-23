# NVIDIA/SkillSpector

⭐ 30,343 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/NVIDIA/SkillSpector) · [官网](https://docs.nvidia.com/skills/scanning-agent-skills) · 组织维护

**安装前扫描 AI agent 技能的安全检测工具**

NVIDIA 开源的 agent 技能安全扫描器，在安装前检测 Claude Code、Codex、MCP 等技能中的漏洞与恶意模式：覆盖 17 类共 71 个漏洞模式（prompt 注入、数据外泄、越权、供应链等），两阶段分析为静态扫描加可选 LLM 语义评估，支持 Git 仓库/URL/zip/目录/单文件输入，输出 0-100 风险评分与 Terminal/JSON/Markdown/SARIF 报告。静态扫描无需模型凭据；SC4 规则实时查询 OSV.dev。该工具属 NVIDIA Verified Skills 流水线，通过扫描的技能发布至 NVIDIA skills catalog。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 18,102 位贡献者
- 涨星:近 1 天 **+88**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 71 个漏洞模式覆盖 17 类：prompt 注入、数据外泄、供应链、MCP 工具投毒等
- 两阶段分析：快速静态扫描 + 可选 LLM 语义评估
- 支持 Git 仓库/URL/zip/目录/单文件输入与 JSON/SARIF 等多种报告格式
- 提供 PyPI 安装、Docker 镜像与 Pi/OpenCode agent 会话内扩展

## 适用场景

- 安装第三方 agent 技能前检查是否存在恶意行为
- 企业 CI/CD 流程中对技能包做安全门禁
- 审计 MCP 服务器配置的最小权限与工具投毒风险
- 供应链场景下核查依赖包来源是否被篡改

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Security scanner for AI agent skills.** Detect vulnerabilities, malicious patterns, and security risks before inst
> L15: SkillSpector helps you answer: **"Is this skill safe to install?"**
> L17: SkillSpector is part of the NVIDIA Verified Skills pipeline, which scans, evaluates, and signs agent skills before 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/SkillSpector 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 26985 --> 30648
    line [27290, 27440, 27670, 27801, 27945, 28062, 28192, 28346, 28537, 28671, 28790, 28876, 28982, 29136, 29324, 29431, 29511, 29587, 29650, 29758, 29821, 29954, 30002, 30059, 30118, 30256, 30343]
```

2026-11-24 27,290 → 2026-12-23 30,343（+3,053）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b7444ccb770d` · [字段定义](../../DATASET.md)*
