# Absurdity233/PhysPCB-Agent

⭐ 6 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Absurdity233/PhysPCB-Agent) · [官网](https://absurdity233.github.io/PhysPCB-Agent/) · 个人维护 · 中文 README

**面向嘉立创EDA工程的物理场感知PCB自动精修Agent**

针对嘉立创EDA专业版 .eprj3 工程的自动化精修工具：内置九个纯 Python 物理内核（压降、瞬态热 FDM、静电场、PEEC PDN、串扰、3D 回流孤岛等），由 LLM 三阶段规划选定修复算子，通过 Append-Only 增量事务原地修改 .epcb2 文件并支持 O(1) 回滚，锁区位移保持 0。交付形式包括 CLI、13 工具 MCP Server、SKILL.md 与中文工作台 UI。需自备 LLM API Key（读环境变量），依托 lceda-pro CLI 做 DRC 验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 13 工具 MCP Server 与 install-skill 一键挂载到 claude/codex/antigravity/cursor 等宿主
- 九大纯 Python 确定性物理内核，零商业软件依赖
- 增量内存折叠事务引擎，支持 O(1) 内存+磁盘同步回滚
- 内置 5 案基准与 3 块社区开源板实测，轨迹存档于 evals/

## 适用场景

- 对嘉立创EDA工程做压降、温升与覆铜缩颈的自动精修
- 将物理精修作为画板 Agent 的下游技能挂载
- 用 PhysPCB-Bench 案例集复现与验真修复结果

## 场景标签

 · 领域:EDA/硬件设计自动化

## 证据(README 行号)

> L3:  AI 时代 PCB 物理场微创手术台：面向嘉立创 EDA 专业版（<code>.eprj3</code> + <code>lceda-pro</code> CLI）的多物理场原地自愈与官方 0-DRC 签核 Agent
> L55:     B --> C["LLM 三阶段规划<br/>根因诊断 → 权衡方案 → 选定算子<br/>(海内外十大云端模型 50/50 全通)"]
> L63: |0→1 画板类|聚焦自然语言生成初版小板，但电热/缩颈/阻抗/回流隐患多|**定位为所有画板 Agent 与开源初版板的下游“物理精修终审引擎”**（CLI + 13 工具 MCP + `SKILL.md` + `AGENTS.

## 星数曲线

```mermaid
xychart-beta
    title "Absurdity233/PhysPCB-Agent 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-13 3 → 2026-12-15 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ca43ac52cb5a` · [字段定义](../../DATASET.md)*
