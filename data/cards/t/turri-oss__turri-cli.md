# turri-oss/turri-cli

⭐ 59 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/turri-oss/turri-cli) · [官网](https://turri.dev) · 组织维护

**开发者用规格驱动的编码 Agent，从系统定义再生代码**

基于 pi 构建的 CLI 编码 Agent：用户以 ***plain 格式维护系统定义（规格、架构决策、测试），Agent 据此生成代码，需求变更时再生受影响代码而非增量修补。采用三模型分工——harness 模型负责定义与规划，coding 与 judge 模型负责实现与判定；测试独立于 Agent 定义，验证实现符合规格。提供 regenerate/drift/lineage 等工具与无人值守再生成。需 Git、Bash、Node.js 22.19+，运行于 macOS/Linux/WSL，另有桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 ***plain 系统定义为唯一事实源，代码由其再生而非提示词修补
- 三模型角色分工（harness/coding/judge），可按会话或项目配置
- 独立测试验证：编码 Agent 不能改动测试使其实现通过
- CLI 工具 turri parse/drift/regenerate 可无模型、无 API key 运行

## 适用场景

- 用规格定义驱动项目从零搭建并随需求演进再生成
- 审查系统定义而非实现细节来掌控软件
- 追踪代码偏离规格的程度（drift）与模块的再生历史
- 夜间无人值守批量再生成代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **turri** is the first coding agent with the power of regenerative software. It gives you back control over engineer
> L146: `init-config`'s models are only a starting point. **turri** is built on pi, so any model pi supports works - Anthr
> L18: **turri** is built on pi and runs on macOS, Linux, and WSL (native Windows via Git Bash is best effort). You'll nee

## 星数曲线

```mermaid
xychart-beta
    title "turri-oss/turri-cli 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 51 --> 60
    line [52, 56, 59, 59]
```

2026-12-02 52 → 2026-12-06 59（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ac37116a7996` · [字段定义](../../DATASET.md)*
