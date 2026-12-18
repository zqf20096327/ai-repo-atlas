# RayTrace-Inc/RayTrace

⭐ 166 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/RayTrace-Inc/RayTrace) · [官网](https://www.raytracer.si/) · 组织维护 · 中文 README

**给 coding agent 沙箱隔离环境并审计其文件与网络行为**

在本地 Lima Linux VM 内以 gVisor 运行 coding agent 的沙箱工具：为 agent 提供 Git 项目的副本以隔离工作区，由独立的 collector 在沙箱外记录进程退出码、文件变更与网络连接，并与 agent 的工具调用记录合并到本地 dashboard 对照核验。支持 Claude Code、Codex、Gemini CLI、OpenCode、Hermes Agent 五种启动方式，可将录制的一次运行 fork 到 Playground 改变指令后对比结果。首次运行需设置 Linux VM，需先审查隔离边界再授予敏感文件访问。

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

- 沙箱内运行 agent，沙箱外 collector 记录进程、文件与网络证据
- agent 工具调用与实际执行记录在 dashboard 中对照
- Playground 可 fork 已录制运行、修改指令后对比结果
- npm 与 pip 两种安装方式，PyPI 包内置 Node.js 运行时

## 适用场景

- 核验 agent 汇报的测试结果是否真的运行且未被篡改
- 让 coding agent 在隔离副本中工作，保持本地检出不被改动
- 录制 agent 运行并对比不同指令下的执行结果

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L5:  Run coding agents in a sandbox. Check their answers against what actually ran.
> L64: A local sandbox runs under gVisor inside a Lima Linux VM. RayTrace brings two records together in the dashboard. Th

## 星数曲线

```mermaid
xychart-beta
    title "RayTrace-Inc/RayTrace 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 143 --> 168
    line [145, 149, 148, 151, 157, 160, 161, 163, 165, 166, 165, 166]
```

2026-12-04 145 → 2026-12-18 166（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `303a419e6651` · [字段定义](../../DATASET.md)*
