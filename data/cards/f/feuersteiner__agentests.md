# feuersteiner/agentests

⭐ 78 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/feuersteiner/agentests) · [官网](https://discord.gg/kESK4bgEPW) · 个人维护

**把业务规则和代码约定编译成可执行测试的 lint 工具**

agentests 将自然语言写的业务规则（如品牌语气）经 coding agent 编译为若干是非问题与本地文本检查，配套 evals 小仓库验证行为，并在 pre-commit hook 中逐文件检查违规、输出 finding 与退出码。check 流程中 glob/grep 本地先行，仅未通过的文件交给模型逐题判断，文本检查与退出码是确定性的。以 npm 包形式提供 CLI 与 TS 库，模型与 provider 可在配置中更换；`validate` 无需 API key，`run`/`eval` 需要配置所指的密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言规则经 coding agent 编译为 narrow yes-or-no 问题与本地文本检查
- 自带 evals 机制：每个 Test 附带 pass/fail/skip 预期用例，可反复验证
- pre-commit hook 检查 staged 提交并指出违规文件
- 模型与 provider 可在 agentests.config.yaml 中按 api/url/model 更换

## 适用场景

- 把市场/品牌部门的语气规范落到每次提交检查
- 用 evals 证明某条约定在代码库中可执行后再启用
- 在 CI 或 pre-commit 中拦截违反业务规则的文件变更

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L12: agentests shows where a decision has not reached the work. Write it once, in plain language. Your
> L111:  reliably. agentests has your agent split it into narrow yes-or-no questions, with local text
> L138: `agentests.config.yaml` names the `decision` model, for `decide`, and the `reasoning` model, for

## 星数曲线

```mermaid
xychart-beta
    title "feuersteiner/agentests 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 85
    line [6, 7, 9, 16, 29, 35, 36, 37, 38, 39, 43, 55, 61, 69, 73, 76, 77, 78, 78]
```

2026-11-19 6 → 2026-12-18 78（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3c23e0b2e2fb` · [字段定义](../../DATASET.md)*
