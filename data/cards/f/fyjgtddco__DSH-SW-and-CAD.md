# fyjgtddco/DSH-SW-and-CAD

⭐ 110 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/fyjgtddco/DSH-SW-and-CAD) · [官网](https://fyjgtddco.github.io/dsh-engineering-site/#home) · 个人维护 · 中文 README

**面向机械设计的 DeepSeek Harness 工程模式插件预设**

以 DeepSeek Harness 0.2.x 为宿主平台的预设与插件集合，围绕「完成工图」流程组织：需求访谈、三维建模、有限元与疲劳校核、工程图输出，用 Python 门禁脚本在关键节点做流程判定。通过 win32com 驱动 SolidWorks 2018–2025，物理校核内置纯 Python/numpy 求解器并可降级到 Gmsh/CalculiX 等外部后端。采用主对话加并行子代理的房间制分工，SolidWorks 使用权由外部监控器排队分配；凭据由宿主进程 HMAC 签名防伪造。仅支持 Windows 与原版 DSH，安装后需重启 DSH。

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

- 驱动 SolidWorks 建模并导出 .SLDDRW/.DWG/.DXF/.PDF 工程图（GB/T 排版）
- 内置 FEA 降级链（解析解→numpy CST/CTE→Gmsh+CalculiX 等）与 Basquin/Miner 疲劳校核
- 材料/物理/领域三大防线门禁，凭据由宿主 HMAC-SHA256 签名且 fail-closed
- 主对话+并行子代理房间制建模，SW 使用权由外部监控器 FIFO 排队

## 适用场景

- 给一句需求让 AI 完成需求访谈、建模、校核到出图的机械设计流程
- 已有完整方案时并行拆件建模并自动总装出图
- 发来三视图让 AI 核对尺寸后建模或补二维图
- 开启仿真时对设计零件做 FEA 与 30 年疲劳寿命核验

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4: > **面向 CAD / SolidWorks 机械设计的 DeepSeek Harness Agent 预设。**
> L55: |真的驱动 SolidWorks 建模|Python `win32com`，SW 2018 ~ 2025，单位 mm|
> L61: |判断能不能交付|材料 / 物理 / 领域 **三大防线** + 看图证据 + 台账一致性|

## 星数曲线

```mermaid
xychart-beta
    title "fyjgtddco/DSH-SW-and-CAD 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 73 --> 113
    line [76, 87, 93, 94, 95, 96, 97, 95, 96, 97, 100, 102, 104, 110, 110]
```

2026-12-02 76 → 2026-12-31 110（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `ad37d3768da2` · [字段定义](../../DATASET.md)*
