# yyexee/zidonghua-shentou

⭐ 521 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yyexee/zidonghua-shentou) · [官网](https://yyexee.github.io/zidonghua-shentou/) · 个人维护 · 中文 README

**开源 AI 渗透测试 Agent：发现需代码验证、可复现**

以 AI Agent 执行渗透测试流程（侦察→验证→利用→报告）的开源框架，同时作为 MCP Server 提供。关键机制是发现分级：AI 找到的可疑点只有在模型之外的代码验证通过后才标记为 VERIFIED，以产出可复现证据为目标。提供 agents（分工）、engine（执行引擎）、playbooks（剧本）等模块，入口有 MCP Server、REST API 与 CLI 三种，附 benchmarks 基准与 GitHub Action CI 集成。安装支持 pipx 与 docker compose。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发现需经模型外代码验证后才标为 VERIFIED
- 多 Agent 分工 + playbook 驱动
- 三入口：MCP Server / REST API / CLI
- 提供 Dockerfile、docker-compose 与 CI action.yml 集成

## 适用场景

- 对目标环境执行自动化的侦察、验证、利用与报告流程
- 通过 MCP Server 将渗透测试能力接入支持 MCP 的客户端
- 在 CI/CD 流水线中集成渗透测试
- 用 benchmarks 量化测试效果

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5: # zidonghua-shentou — 开源 AI 自动化渗透测试 Agent
> L16: 开源 AI 渗透测试框架与 MCP Server：AI 负责找可疑点，但一个发现只有在「模型之外的代码」验证通过后，才被标为 VERIFIED——产出是能复现的证据而不是猜测。框架提供 agents/（分工）、engine/（执行

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/zidonghua-shentou 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 513 --> 515
    line [514, 514]
```

2027-01-01 514 → 2027-01-02 514（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e93cba470928` · [字段定义](../../DATASET.md)*
