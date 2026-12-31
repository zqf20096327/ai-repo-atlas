# turri-oss/turri-cli

⭐ 60 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/turri-oss/turri-cli) · [官网](https://turri.dev) · 组织维护

**以系统定义为中心再生成代码的 CLI 编码 agent**

基于 pi 构建的命令行编码 agent，核心理念是维护 plain 文本格式的系统定义（memento）作为唯一事实来源：用户描述意图，turri 将其捕获为可审查的系统定义并生成代码；需求变化时更新定义并再生成受影响代码，而非逐条 prompt 打补丁。采用 harness/coding/judge 三模型分工，测试独立定义且 agent 不可改动，验证生成实现是否合规。支持捕获既有代码库、桌面版、Docker 运行。运行于 macOS/Linux/WSL，需 Git、Bash、Node.js 22.19+。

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

- memento 系统定义作为事实来源，需求变化时再生成代码而非打补丁
- harness/coding/judge 三模型分工，可用 --harness-model/--coding-model 指定
- 独立定义的一致性测试，编码 agent 不可修改测试
- capture 工具可将既有代码库蒸馏为系统定义

## 适用场景

- 用自然语言描述需求生成并演进小型应用
- 对既有仓库做 /capture 生成系统定义后按需再生成
- 跟踪代码与系统定义的偏差（drift）与模块谱系（/lineage）
- 在 Docker 或桌面版中以图形界面方式运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **turri** is the first coding agent with the power of regenerative software. It gives you back control over engineer
> L20: **turri** is built on pi and runs on macOS, Linux, and WSL (native Windows via Git Bash is best effort). You'll nee
> L174: `turri login`'s models are only a starting point. **turri** is built on pi, so any model pi supports works - Anthr

## 星数曲线

```mermaid
xychart-beta
    title "turri-oss/turri-cli 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-30", "2026-12-31"]
    y-axis "stars" 51 --> 61
    line [52, 56, 59, 60, 60]
```

2026-12-02 52 → 2026-12-31 60（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2a71c120bb67` · [字段定义](../../DATASET.md)*
