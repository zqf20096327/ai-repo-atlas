# turri-oss/turri-cli

⭐ 59 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/turri-oss/turri-cli) · [官网](https://turri.dev) · 个人维护

**面向开发者的再生软件编码代理 CLI：维护系统定义而非代码**

基于 pi 构建的编码代理命令行工具，围绕『代码可丢弃、系统定义持久』的再生软件方法：用户以 ***plain 格式描述意图（规格、架构决策、测试），经审阅后代理据此生成代码，并用独立定义的一致性测试验证实现；需求变化时重新生成受影响的代码而非打补丁。采用三模型分工（harness/coding/judge），支持 pi 所接的任意模型提供方，提供 regenerate、drift、/lineage、/sentinel 等工具与面板、侧栏界面。要求 Git、Bash、Node.js 22.19+，运行于 macOS/Linux/WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 ***plain 系统定义为唯一事实源，按需重生成受影响代码
- 三模型角色分工：harness 对话规划、coding 写码、judge 验证一致性
- 独立定义的测试约束代理：代理不能改动测试使其实现通过
- 提供 regenerate/drift//lineage 等工具追踪代码与定义的漂移

## 适用场景

- 以规格驱动的 iterative 方式从零构建小型应用
- 需求频繁变化时重生成代码而非累积补丁
- 在已有代码库中建立 plain/ 系统定义并在此之上继续开发

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **turri** is the first coding agent with the power of regenerative software. It gives you back control over engineer
> L148: `init-config`'s models are only a starting point. **turri** is built on pi, so any model pi supports works - Anthr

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a4a321eaf06b` · [字段定义](../../DATASET.md)*
