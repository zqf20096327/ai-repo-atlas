# fyjgtddco/DSH-SW-and-CAD

⭐ 94 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/fyjgtddco/DSH-SW-and-CAD) · [官网](https://space.bilibili.com/3537104783018949?spm_id_from=333.1007.0.0) · 个人维护

**面向机械设计的 DeepSeek Harness Agent 预设，带门禁出工图**

这是 DeepSeek Harness（DSH）0.2.x 的「工程模式」预设插件，把 CAD/SolidWorks 机械设计流程组织为需求访谈→三维建模→有限元校核→出图交付的长流程。核心机制是代码级门禁：材料/物理/领域三大防线、宿主签名凭据、看图证据，未通过则流程拒绝交付。通过 win32com 驱动 SolidWorks 2018~2025 建模，自带纯 Python FEA 与疲劳校核（可降级到 Gmsh/CalculiX 等外部求解器），支持多子代理分房间并行建模，由外部监控器对单实例 SW 发放使用权。仅支持 Windows，需 Python+pywin32+numpy。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- win32com 驱动 SolidWorks 建模，导出 .SLDDRW/.DWG/.DXF/.PDF 工程图
- 材料/物理/领域三大防线门禁，HMAC-SHA256 宿主签名凭据防伪造
- 纯 Python+numpy FEA（CST/CTE）与 Basquin S-N+Miner 疲劳校核，可降级链到外部求解器
- 多房间子代理并行建模，外部监控器 FIFO 管理单实例 SW 使用权

## 适用场景

- 让 AI 从一句需求生成可交付的机械工程图
- 装配体多零件并行建模与总装
- 对 AI 生成的设计做材料、有限元与国标规范校核

## 场景标签

`工作流自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4: > **面向 CAD / SolidWorks 机械设计的 DeepSeek Harness Agent 预设。**
> L5: > 以「完成工图」为唯一目标：需求访谈 → 三维建模 → 有限元校核 → 出图交付，
> L56: |自己算有限元|纯 Python + numpy（2D CST / 3D CTE），可选 Gmsh / CalculiX / Code_Aster / SW Simulation|

## 星数曲线

```mermaid
xychart-beta
    title "fyjgtddco/DSH-SW-and-CAD 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 35 --> 99
    line [40, 47, 53, 57, 58, 59, 60, 62, 64, 67, 68, 70, 76, 87, 93, 94, 94]
```

2026-11-01 40 → 2026-12-06 94（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `2883a2c8330d` · [字段定义](../../DATASET.md)*
