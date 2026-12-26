# TrillyD13/3d-printing-skill

⭐ 11 · Python · MIT · 推送 2026-08-19 · [GitHub](https://github.com/TrillyD13/3d-printing-skill) · 个人维护

**面向 Bambu Lab 打印工作流的 Claude 技能：保接口缩放、切片、打印日志**

一个安装在 Claude Code / Claude Desktop 中的技能包，覆盖 3D 打印闭环：缩放 STL/3MF 时保持磁铁孔、轴承座等硬件接口原始尺寸并数值验证；拒绝虚构切片配置，经 Bambu 打印机 MCP 切片或回交基于用户设置的项目 3MF；附可查询的打印日志（记录材料、设置、结果与有效修复方案）。默认针对 Bambu H2C/0.4 喷嘴/PETG 配置，编辑 SKILL.md 一个块即可适配其他机型。需要 Python 3.10+ 及一组 mesh 处理库；打印机 MCP 与参数化渲染服务器为可选组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 保接口缩放：主体按比例缩放，磁铁孔等硬件接口保持原尺寸并以数值验证（±0.02 mm）
- 拒绝虚构切片配置：经 Bambu 打印机 MCP 切片或生成基于用户设置的项目 3MF
- 可查询打印日志，记录并复用已验证的修复方案
- gridfinity 基板/收纳盒生成与无依赖 STL 回退脚本（numpy + stdlib）

## 适用场景

- 放大模型后磁铁、轴承等硬件仍然要装得进去
- 不手写机器配置文件，避免切片出问题的 G-code
- 同一问题反复出现时，先查打印日志里上次怎么修好的

## 场景标签

 · 领域:3D 打印/CAD 工具

## 证据(README 行号)

> L3: A Claude skill for the whole 3D printing loop on Bambu Lab printers: edit and
> L17: shaft hole no longer fits any movement you own. This skill scales the *body*
> L88: 3. The edit runs through the bundled scripts or short trimesh/build123d code.

## 星数曲线

```mermaid
xychart-beta
    title "TrillyD13/3d-printing-skill 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-12 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 low · 依据 README sha `a782d75a7f34` · [字段定义](../../DATASET.md)*
