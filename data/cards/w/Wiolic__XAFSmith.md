# Wiolic/XAFSmith

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/Wiolic/XAFSmith) · 个人维护 · 中文 README

**给不写代码的化学/材料研究者的 XAFS 谱分析软件，可由 AI 助手操作**

面向懂 XAFS 原理但不写程序的化学与材料研究者，处理同步辐射 X 射线吸收谱（XANES+EXAFS）：能量校准、归一化、FEFF 计算、EXAFS 快速/精细拟合、线性组合拟合、价态估算、Origin 图导出与中英文方法段落生成。计算核心为 Larch 与内置 FEFF6L/FEFF8L。提供两种用法：PySide6 图形界面覆盖全部功能；项目附带 AGENTS.md 说明文件，Claude Code、Codex、Cursor 等 AI 助手可读取后调用 xafsmith 命令完成处理并在界面中核验。Windows 提供安装包，macOS/Linux 从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 63 个内置结构（取自 COD）一键 FEFF 计算，内置 FEFF6L/FEFF8L 无需另装
- 快速拟合面向首次做 EXAFS 拟合的用户：自动定窗、经验初值、逐条质量检查
- 项目附带 AGENTS.md，Claude Code/Codex/Cursor 等 AI 助手可通过命令操作全部流程
- 一键导出 Origin 工程（.opju）、Athena 工程文件与期刊格式图

## 适用场景

- 机时测回几十条谱后一键完成能量校准与归一化
- 第一次做 EXAFS 拟合，用快速拟合从内置结构开始
- 序列样品（时间/电位/温度）联合拟合并出配位数趋势图
- 用中文让 AI 助手完成拟合与出图，再在界面里逐项核验

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L5: **可连接 AI 助手（agent）的同步辐射 XAFS 分析软件。**
> L9: - **🖱 鼠标**：图形界面覆盖全部功能，不需要写代码、不需要命令行；
> L134: AI 助手（agent）是能在你电脑上读文件、运行程序的 AI，例如 **Claude Code**、**Codex**、**Cursor**。

## 星数曲线

```mermaid
xychart-beta
    title "Wiolic/XAFSmith 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `075217bc2b17` · [字段定义](../../DATASET.md)*
