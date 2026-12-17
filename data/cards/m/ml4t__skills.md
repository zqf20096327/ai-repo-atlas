# ml4t/skills

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/ml4t/skills) · [官网](https://ml4trading.io) · 组织维护

**为 AI 编码助手提供量化交易 ML 工作流的 61 个技能文件**

把《Machine Learning for Algorithmic Trading》第三版的方法纪律转成编码 agent 可读取的运行时指导：61 个独立 SKILL.md 文件，按概念、数据、特征、验证、回测、组合、高级 AI、生产、基础设施、工作流 10 个类别组织，每个技能用 WRONG/CORRECT 模式教授数据泄漏、前视偏差、回测过拟合等失败的防范方法。纯 Markdown，无脚本、无网络调用，通过 install.sh 以符号链接或复制方式装入 agent 的技能目录，可选衔接 ml4t-* 生产库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 61 个 SKILL.md 技能覆盖量化研究全流程的 10 个类别
- 概念先行的 WRONG/CORRECT 模式，防范数据泄漏与回测过拟合等失败
- 纯 Markdown 无可执行脚本、无 hooks、无网络调用
- 提供幂等的 install.sh 安装脚本，支持符号链接与 --copy/--prune/--uninstall

## 适用场景

- 让 Claude Code、Codex 等编码 agent 在写量化策略时遵循防泄漏方法
- 按章节对照书籍学习量化交易 ML 的工作流
- 为因子研究与回测建立可复用的检查清单

## 场景标签

`编码 Agent` `金融量化` · 领域:编码与开发

## 证据(README 行号)

> L5: 61 standalone skills that teach AI coding assistants the Machine Learning for Trading workflow from *Machine Learnin
> L9: Each skill is a plain `SKILL.md` file with YAML frontmatter and concise procedural guidance. Installing them means p
> L20: - **Agent portability**: the files are standard Markdown and can be used by Claude Code, Codex/OpenAI agents, or an

## 星数曲线

```mermaid
xychart-beta
    title "ml4t/skills 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 46 --> 75
    line [48, 49, 50, 52, 53, 54, 56, 58, 61, 67, 68, 69, 71, 73, 73]
```

2026-11-18 48 → 2026-12-17 73（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `641f3410da74` · [字段定义](../../DATASET.md)*
