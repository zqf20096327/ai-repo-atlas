# turri-oss/turri-cli

⭐ 60 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/turri-oss/turri-cli) · [官网](https://turri.dev) · 组织维护

**用系统定义再生成代码的编码 agent CLI**

turri 是一个 Node.js 命令行编码 agent，核心机制是再生式软件：用户以 ***plain 格式维护可审查的系统定义（memento），agent 从定义生成代码；需求变化时重新生成受影响的代码而非叠加补丁，并用独立测试验证实现与定义一致。支持从现有代码库通过 /capture 抽取定义后再生。依赖 pi 运行时接入模型，支持 harness/coding/judge 三个模型角色分别配置。运行于 macOS、Linux、WSL，另有桌面应用与 Docker 运行方式。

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

- 以 ***plain 系统定义为源，重新生成受影响代码而非打补丁
- agent 不能修改独立测试，实现须通过一致性验证
- capture/regenerate/drift/lineage 等工具管理代码代际
- harness、coding、judge 三个模型角色可分别配置

## 适用场景

- 从可审查的系统定义生成并维护代码
- 在现有代码库上抽取定义并重新生成模块
- 按需为不同 agent 角色配置不同模型以控制成本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **turri** is the first coding agent with the power of regenerative software. It gives you back control over engineer
> L174: `turri login`'s models are only a starting point. **turri** is built on pi, so any model pi supports works - Anthr
> L20: **turri** is built on pi and runs on macOS, Linux, and WSL (native Windows via Git Bash is best effort). You'll nee

## 星数曲线

```mermaid
xychart-beta
    title "turri-oss/turri-cli 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-30", "2027-01-02"]
    y-axis "stars" 55 --> 61
    line [56, 59, 60, 60]
```

2026-12-04 56 → 2027-01-02 60（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f9d0f668c9f0` · [字段定义](../../DATASET.md)*
