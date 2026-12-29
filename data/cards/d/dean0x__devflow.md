# dean0x/devflow

⭐ 23 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/dean0x/devflow) · [官网](https://dean0x.github.io/x/devflow/) · 个人维护

**给 Claude Code 加多角色审查与合规流程的 CLI 框架**

以 Claude Code 插件/CLI 形式提供的开发流程框架：用一组斜杠命令覆盖探索、研究、规划、实现、自审、bug 分析、代码审查、修复与发布等环节。代码审查可配置最多 20 个单一职责审查 agent，审查结论经 triage 判定；可选合规模块按 GDPR、HIPAA、PCI DSS、SOC 2、ISO 27001、SOX 六种框架在改动触及受监管代码时加入合规审查，并把测试证据挂在 pull request 上。知识通过 git 在团队间共享，需 Node.js 22.15+、git 与 gh。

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

- 最多 20 个单一职责审查 agent，带严重度、置信度与修复建议
- 六种合规框架（GDPR/HIPAA/PCI DSS/SOC 2/ISO 27001/SOX）按需启用
- 计划、实现、审查、发布等流程封装为 /devflow:* 斜杠命令
- 可为各 agent 指定不同 provider 与模型，支持 fallback

## 适用场景

- 在 Claude Code 工作流中加入多角色代码审查与发现裁决
- 金融/医疗等受监管代码库要求变更带合规证据
- 把一句话需求经计划与实现推进到 pull request
- 团队通过 git 共享 agent 积累的代码知识与会话经验

## 场景标签

`代码审查` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L57: A harness runs one agent. A meta harness runs the whole organization. Devflow covers every stage, from the first qu
> L113: You need Claude Code, Node.js 22.15 or later (not version 23), git and the `gh` command.

## 星数曲线

```mermaid
xychart-beta
    title "dean0x/devflow 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-29"]
    y-axis "stars" 20 --> 24
    line [21, 23, 23]
```

2026-11-30 21 → 2026-12-29 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `40684bca2355` · [字段定义](../../DATASET.md)*
