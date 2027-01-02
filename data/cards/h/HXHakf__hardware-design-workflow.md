# HXHakf/hardware-design-workflow

⭐ 4 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/HXHakf/hardware-design-workflow) · [官网](https://hxhakf.github.io/hardware-design-workflow/) · 个人维护 · 中文 README

**基于嘉立创 EDA 的 AI 硬件设计工作流：需求到打样**

一组面向 Agent Skills 的硬件设计技能与配套脚本，围绕嘉立创 EDA 专业版组织为五个阶段：需求梳理、器件选型、原理图绘制、PCB 布局布线、制造预检与打样文件准备。以一块双层墨水屏相框板（R19）为完整示例工程，提供功耗预算、布线统计、逐脚网表核对、布局预览等 Python 工具。实际读写依赖桌面客户端的 LCEDA-Pro 与 eda.* API，离线模式仅生成设计草稿与预览，不产出可投板文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五阶段技能目录（SKILL.md）注册到本地 Agent 宿主使用
- 逐脚网表核对工具可拦截缺失或变更的连接（合成板 14 脚样例）
- 布线分批、布线统计与制造预检脚本，Gerber 分析依赖 Gerbonara
- 离线体验仅需 Git 与 Python 3.10+，无需启动 EDA

## 适用场景

- 把一句产品需求交给 AI 助手推进到原理图、PCB 和打样资料
- 复用 BOM、原理图或 PCB 继续已有硬件项目
- 投板前核对网表一致性、丝印与贴片坐标

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: **用 AI 助手和嘉立创 EDA 专业版，把一句产品需求做成可编辑的原理图、PCB 和打样资料。** 可以从零开始，也可以从已有的 BOM、原理图或 PCB 继续。
> L20: 3. **做自己的板**　安装所需技能，在支持 Agent Skills 的助手里打开仓库，发出上面的需求，换成你的产品、供电条件和交付目标。整板与局部任务入口
> L262: 先下载仓库并解压，或使用离线体验中的 Git 命令克隆。按 AGENTS.md 找到五个阶段，在本地宿主中注册各阶段含 `SKILL.md` 的完整目录。Codex 可使用 `~/.agents/skills/`。需求、选型和预

## 星数曲线

```mermaid
xychart-beta
    title "HXHakf/hardware-design-workflow 星数(近 3 点)"
    x-axis ["2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `71c2166b1620` · [字段定义](../../DATASET.md)*
