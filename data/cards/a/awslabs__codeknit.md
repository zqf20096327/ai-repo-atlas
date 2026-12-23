# awslabs/codeknit

⭐ 10 · Go · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/awslabs/codeknit) · [官网](https://awslabs.github.io/codeknit/) · 组织维护

**把代码库提取为 LLM 友好结构图的静态分析工具**

codeknit 是 AWS Labs 出品的静态代码结构提取器，将源码解析为包含函数签名、类层级、调用关系与模块边界的紧凑中间表示（.skt），供 LLM 直接读取以制定跨文件重构方案。核心命令覆盖解析、模糊哈希查重、交互式 HTML 图谱可视化、22 种图算法结构分析（循环依赖、死代码、上帝类等）以及基于 Git 历史的热点排序。以 Claude Code/Codex/Kiro 插件分发，也可下载预编译二进制或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输出紧凑 .skt 结构图：函数签名、类层级、调用关系，无实现细节噪声
- fingerprint 基于归一化语义操作的模糊哈希，支持跨语言重复代码检测
- graph analyze 内置 22 种结构算法（Tarjan SCC、PageRank、扇入扇出等）
- 以插件形式接入 Claude Code、Codex、Kiro，技能首次运行时自动下载二进制

## 适用场景

- 让 AI 编码助手基于全库结构图制定大规模重构计划
- 跨语言检测重复与近似重复代码
- 分析循环依赖、死代码、上帝类等代码质量问题
- 结合 Git 历史定位变更热点与时间耦合文件

## 场景标签

 · 领域:开发者工具/代码分析

## 证据(README 行号)

> L3: A static code structure extractor. `codeknit` parses source code and extracts structural information (functions, cla
> L13: codeknit ships as a plugin for Claude Code, Codex, and Kiro. It contains a single `codeknit` skill that teaches the

## 星数曲线

```mermaid
xychart-beta
    title "awslabs/codeknit 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e4819024ec3f` · [字段定义](../../DATASET.md)*
