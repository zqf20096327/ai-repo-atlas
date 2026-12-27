# fyjgtddco/DSH-SW-and-CAD

⭐ 102 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fyjgtddco/DSH-SW-and-CAD) · [官网](https://space.bilibili.com/3537104783018949?spm_id_from=333.1007.0.0) · 个人维护 · 中文 README

**给机械设计者的 DeepSeek Harness 工程模式预设：建模到出图**

面向 CAD/SolidWorks 机械设计的 DeepSeek Harness 0.2.x Agent 预设与插件集，以完成工图为目标串联需求访谈、三维建模、有限元校核与出图交付。包含 7 个技能、12 个门禁/桥接脚本与 14 个物理模块；关键流程闸门以 Python 代码强制执行，凭据由宿主进程 HMAC 签名防伪造。支持多子代理并行建模与 SW 使用权外部监控排队。限 Windows、需 SolidWorks 2018~2025 与 Python 3.8+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 win32com 驱动 SolidWorks 2018~2025 建模与出图
- 内置有限元与疲劳校核（numpy CST/CTE，可选 Gmsh/CalculiX 等）
- 材料/物理/领域三大硬门禁，凭据由宿主进程签名
- 多子代理并行建模，SolidWorks 使用权由外部监控器 FIFO 排队

## 适用场景

- 从一句需求出发完成零件三维建模与工程图交付
- 装配体拆分多房间并行建模并自动总装
- 对设计做有限元静力与 30 年寿命疲劳校核
- 按 GB/T 规范出三视图并做图纸几何校验

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4: > **面向 CAD / SolidWorks 机械设计的 DeepSeek Harness Agent 预设。**
> L5: > 以「完成工图」为唯一目标：需求访谈 → 三维建模 → 有限元校核 → 出图交付，
> L55: |真的驱动 SolidWorks 建模|Python `win32com`，SW 2018 ~ 2025，单位 mm|

## 星数曲线

```mermaid
xychart-beta
    title "fyjgtddco/DSH-SW-and-CAD 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 65 --> 105
    line [68, 70, 76, 87, 93, 94, 95, 96, 97, 95, 96, 97, 100, 102]
```

2026-11-28 68 → 2026-12-27 102（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1a4f5693d793` · [字段定义](../../DATASET.md)*
