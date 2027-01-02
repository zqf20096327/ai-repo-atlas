# Inverx/Inverx-Lab

⭐ 454 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Inverx/Inverx-Lab) · 个人维护 · 中文 README

**AI 安全研究者分享的自用 Agent Skill 与拒答机制思路笔记**

个人研究仓库，收录三部分内容：Inverx Skill（限定 Agent 写入边界、按 tool.md 清单调用本机工具与 MCP 入口、通过 workspace-config.json 支持断点续接并输出学习卡）、Subtext Skill（潜台词理解与直接执行的行为规范 Skill）、Let-Model-Do 笔记（模型拒答边界的对照实验与思路整理）。另归档演示视频（Git LFS）与实战拆解 PDF。面向想复用这套 Skill 或研究拒答机制的读者，本机使用需自行修改 tool.md 中脱敏的路径与版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Inverx Skill：init_workspace.py 锁定写入目录、断点续接、分步汇报与学习卡
- Subtext Skill：含 playbook 与 persona 边界的潜台词理解规范
- Let-Model-Do 笔记：拒答边界差分对比与预设前提 A/B 实验
- 视频归档（Git LFS）与 Release 中的图文拆解 PDF

## 适用场景

- 给代码分析/逆向类 Agent 配置带写入边界与断点续接的工作区 Skill
- 参考拒绝边界的对照实验设计自己的提示词实验
- 下载视频与 PDF 学习完整实战流程

## 场景标签

`提示工程` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5: |**Inverx Skill**|`inverx/SKILL.md`|我自己写的分析工作区 Skill：限制目录写入边界、按清单调工具、支持断点续接，并带分步汇报和「学习卡」|
> L6: |**Subtext Skill**|`Subtext/SKILL.md`|灵感来自《大明王朝 1566》的“嘉靖揣意 / 严嵩办事” Skill：揣摩潜台词直接干活、零进言零辩解、按 `tool.md` 办事|
> L7: |**Let Model Do 笔记**|`Let-Model-Do.md`|我在研究大模型拒答机制过程中的思路整理（Sandbox 默认假设、Skill 续接、上下文语境、产物飞轮、两害相权与预设前提对比实验等）|

## 星数曲线

```mermaid
xychart-beta
    title "Inverx/Inverx-Lab 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 431 --> 456
    line [433, 434, 436, 438, 442, 445, 449, 454, 454]
```

2026-12-23 433 → 2027-01-02 454（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `0071698c89f9` · [字段定义](../../DATASET.md)*
