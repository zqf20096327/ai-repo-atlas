# gal-a/qikly

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/gal-a/qikly) · [官网](https://www.qikly.com/) · 个人维护

**从验收标准生成测试套件并驱动代码收敛的测试工具**

qikly 是一个 Python 测试工具：先对代码副本植入故障评估现有测试盲区（--score，免费无 key），再从验收标准生成任务文件（--scaffold），由看不到验收标准的测试 agent 写 pytest 套件、由看不到标准的独立编码 agent 修复代码副本直至收敛（--tasks），可产出测试与完整审计记录。通过 MCP server 接入 VS Code 与 Claude Code，也可作为 CLI 运行。限定自包含 Python 数据变换模块，不支持大型仓库，收敛失败是正常结果；需要 GNU patch，未收敛会退出非零。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 故障植入评分（--score）免费无 key，找出测试未覆盖的行为缺口
- 测试与编码双 agent 信息隔离：编码 agent 永远看不到验收标准，并有 withheld 测试防止泄露
- 三阶段流程：先从规范生成集成/系统测试，再写实现，最后生成单元测试
- 以 MCP server 运行并提供 Claude Skill 安装

## 适用场景

- 评估他人或 AI 写的 Python 模块的测试盲区
- 从验收标准独立生成测试后再驱动实现收敛
- CI 中只对 pull request 变更行做测试评分

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L130: ## Use it from your coding agent
> L150: qikly takes the answer key away from the student. It writes a test suite from
> L220: Gemini by default; OpenAI and Anthropic are supported. One provider per run.

## 星数曲线

```mermaid
xychart-beta
    title "gal-a/qikly 星数(近 11 点)"
    x-axis ["2026-11-10", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09"]
    y-axis "stars" 18 --> 38
    line [19, 21, 22, 23, 24, 25, 26, 33, 34, 36, 37]
```

2026-11-10 19 → 2026-12-09 37（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `767752b478d2` · [字段定义](../../DATASET.md)*
