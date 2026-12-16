# ml4t/skills

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/ml4t/skills) · [官网](https://ml4trading.io) · 个人维护

**61 个教编码代理做量化交易 ML 研究的技能文件集**

将《Machine Learning for Algorithmic Trading》第 3 版的量化研究方法转化为编码代理可读取的 SKILL.md 技能文件，共 61 个，按概念、数据、特征、验证、回测、组合、高级 AI、生产、基础设施与工作流十类组织。每个技能采用问题→错误代码→正确代码→护栏→清单的结构，防止数据泄漏、前视偏差、过拟合回测等失败模式。纯 Markdown、无执行脚本、无网络调用，通过 install.sh 以符号链接方式展平安装到代理技能目录。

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

- 61 个独立技能分 10 类，覆盖从数据构建到实盘监控的完整工作流
- 概念优先的 WRONG/CORRECT 对比模式与可执行检查清单
- 纯 Markdown 实现，无脚本、无 hook、无 MCP、无网络调用
- install.sh 支持符号链接与复制两种安装方式，幂等且不覆盖他建目录

## 适用场景

- 让 Claude Code/Codex 在做量化策略研究时规避数据泄漏与前视偏差
- 按分阶段工作流完成从因子假设到回测验证的案例研究
- 为自主研究代理添加治理与审批护栏

## 场景标签

`金融量化` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: 61 standalone skills that teach AI coding assistants the Machine Learning for Trading workflow from *Machine Learnin
> L9: Each skill is a plain `SKILL.md` file with YAML frontmatter and concise procedural guidance. Installing them means p

## 星数曲线

```mermaid
xychart-beta
    title "ml4t/skills 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 45 --> 75
    line [47, 48, 49, 50, 52, 53, 54, 56, 58, 61, 67, 68, 69, 71, 73]
```

2026-11-17 47 → 2026-12-16 73（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `91e7a6d811d7` · [字段定义](../../DATASET.md)*
