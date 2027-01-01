# samchon/ttsc

⭐ 373 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/samchon/ttsc) · [官网](https://ttsc.dev/) · 个人维护

**面向 TypeScript 开发者的 typescript-go 编译工具链**

基于 typescript-go 的工具链：`ttsc` 作为 tsc 的替代命令读取相同 tsconfig.json 并支持编译期插件；`ttsx` 先做全项目类型检查再执行文件，可经 ttsc/register 挂入 Node 或测试运行器；`@ttsc/lint` 在类型检查流内提供 720+ 条 lint 规则与 Prettier 移植格式化；`@ttsc/evidence` 将文档规格变成编译期义务，未应答即构建失败；`@ttsc/graph` 通过 MCP server 向 coding agent 暴露类型检查器解析的代码图。另有 Vite/webpack/Rollup 等打包器与 VS Code 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tsc 直接替代，同一 tsconfig 与插件机制（含 typia）
- @ttsc/evidence 将文档规格变为编译期义务，构建强制覆盖
- @ttsc/graph 提供 MCP server，向 coding agent 输出类型解析代码图
- @ttsc/lint 在类型检查流内完成 720+ 规则 lint 与格式化

## 适用场景

- 替代 tsc/ts-node/tsx 完成带类型检查的构建与执行
- 在 CI 中把 lint、格式化并入同一次类型检查
- 要求代码对文档规格逐条应答并强制覆盖率
- 为 coding agent 提供减少 token 消耗的代码图查询

## 场景标签

 · 领域:开发工具/编译工具链

## 证据(README 行号)

> L7: A `typescript-go` toolchain for compiler-powered plugins and type-safe execution.
> L18: `ttsc` is a drop-in replacement for `tsc`. It reads the same `tsconfig.json`, takes the same flags, and emits the s
> L113: That server exposes one typed MCP tool over a graph the type checker resolved. Answers never carry file bodies, so

## 星数曲线

```mermaid
xychart-beta
    title "samchon/ttsc 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-30", "2027-01-01"]
    y-axis "stars" 367 --> 374
    line [368, 370, 371, 372, 371, 373, 373]
```

2026-12-03 368 → 2027-01-01 373（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `56def11e5854` · [字段定义](../../DATASET.md)*
