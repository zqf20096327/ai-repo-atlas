# smithersai/smithers

⭐ 472 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/smithersai/smithers) · [官网](https://smithers.sh) · 组织维护

**为开发者构建可持久化、带构建缓存机制的 coding-agent 工作流引擎**

基于 TypeScript 与 Effect 4 的持久化工作流引擎，将编码 agent 的执行封装为类型化 flow：先声明纯 schema 并在内存中生成可打印的步骤图，再逐步执行。步骤通过 idempotencyKey、fileBoundary 哈希与 implementationVersion 标识，上游输出未变化时下游步骤可复用，支持崩溃后恢复与流程修改后保留已完成步骤。提供 smthrs CLI、@smthrs/* npm 库、smithers-ci 增量 CI 工具及 smithers.sh 在线浏览应用，运行需 Node.js 22.19+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于构建缓存思路的步骤复用：上游输出字节未变时保留已完成步骤
- Plan-before-run 机制：先在内存生成步骤图，可打印预览
- 提供 CLI、npm 库、增量 CI 工具（smithers-ci）与在线应用（smithers.sh）
- human-in-the-loop：编辑与命令执行前请求确认

## 适用场景

- 将 issue 转为经过测试的代码变更供人工 review
- 修改编码 agent 流程时保留未受影响的步骤结果
- 对 TypeScript 仓库做增量 CI 检查与预测性失败排序

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22: Smithers runs coding-agent backpressure as a typed **flow** on Effect 4 built around two choices:
> L157: Smithers (`smithersai/smithers`, smithers.sh) is the general-purpose core of the `smithersai/*` ecosystem: durable

## 星数曲线

```mermaid
xychart-beta
    title "smithersai/smithers 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-31"]
    y-axis "stars" 450 --> 474
    line [452, 454, 460, 468, 469, 470, 471, 472, 472]
```

2026-12-02 452 → 2026-12-31 472（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `976e655030c9` · [字段定义](../../DATASET.md)*
