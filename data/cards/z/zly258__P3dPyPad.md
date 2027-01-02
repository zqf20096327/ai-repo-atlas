# zly258/P3dPyPad

⭐ 25 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/zly258/P3dPyPad) · [官网](https://zly258.github.io/P3dPyPad/) · 个人维护 · 中文 README

**给 Plant 3D 工程师的参数化构件生成与库管理工具，AI 辅助免编程**

面向 AutoCAD Plant 3D 的参数化构件工具集：Plant 3D 插件提供 F5 免重启热更新、批量验证、一键部署与清理回滚；独立 Python 工作台基于 PySide6 + Manifold-3D 离线复刻外形并管理 .acat/.pcat/SQLite 库；浏览器端提供节点搭积木建模、3D 测量与 639 个案例预览。AI Skills 技能包把脚本编写规则固化为技能，输入尺寸表、图纸或描述即可生成参数化 Python 脚本、规格 CSV 与四档缩略图。插件需对应版本 AutoCAD Plant 3D，离线验证不等价于真机 ACIS 实体验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Skills 从图纸、样本和尺寸表生成脚本、规格 CSV 与四档缩略图
- F5 免重启热更新与批量验证流水线（PYPAD / PYBATCH）
- 支持 Plant 3D 2019-2027 双版本编译（net472 / net8.0-windows）
- 浏览器端免安装积木建模，43 类图元与 639 个构件案例

## 适用场景

- 不会 Python 的工程师从厂家样本生成可入库的参数化构件
- 在 Plant 3D 真机中调试、批量测试并部署元件库与等级库
- 不启动 AutoCAD 离线核对外形、生成预览图并管理目录
- 把连续圆管路径批量转换为槽式电缆桥架构件

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: **从厂家样本到可用元件库，不必先学会 Python。** 提供图纸、尺寸表或自然语言需求，配合支持 Skills 的 AI Agent 即可按规则生成参数化 Python 脚本、规格 CSV 和四档缩略图。再用 Plant 3D
> L97: - **多版本兼容**：同时编译 `net472`（Plant 3D 2019-2024）与 `net8.0-windows`（2025-2027），通过标准 `P3dPyPad.bundle` 自动加载。
> L131: |**AI 技能包（双技能）**|配合支持 Skill 的 AI 助手生成脚本或积木 `.p3d.json`|plant3d-python-cad-generator ｜ plant3d-block-json|

## 星数曲线

```mermaid
xychart-beta
    title "zly258/P3dPyPad 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-12-28 23 → 2027-01-02 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `49f1c2d56b10` · [字段定义](../../DATASET.md)*
