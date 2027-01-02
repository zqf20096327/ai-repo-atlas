# abdelaalimouid/tellgis

⭐ 77 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/abdelaalimouid/tellgis) · [官网](https://abdelaalimouid.github.io/tellgis/) · 个人维护 · 中文 README

**让 AI agent 执行 QGIS 制图工作并检查常见隐性错误的技能**

一个面向 AI agent（如 Claude Code、Codex）的 QGIS 工作技能：用户用自然语言提出制图请求，agent 调用 QGIS 自带工具完成地图制作，流程为先出计划、经用户批准后执行，最后按 40 类常见错误清单做检查（坐标互换、单位/坐标系、面积统计、制图要素缺失等）并生成报告。卫星影像检查部分可脱离 QGIS 与 AI 独立运行，以 PyPI 包提供 CLI 与 Python 接口。需本机安装 QGIS 3/4 及可在本机执行命令的 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个任务结束时按 40 类已知错误清单检查并阻止错误结果
- 步骤编号并附 QGIS 菜单路径，可手动复现
- 支持 Sentinel-2/Landsat 影像检查，可脱离 QGIS 与 agent 独立运行
- 提供 Claude Code 插件与手动解压两种安装方式

## 适用场景

- 用自然语言让 agent 完成 GIS 分析制图并自动核查结果
- 检查 Sentinel-2/Landsat 波段文件夹的指数计算是否可靠
- 为现有 QGIS 项目叠加 csv/Excel 数据并统计

## 场景标签

 · 领域:地理信息/遥感工具

## 证据(README 行号)

> L4: An open source skill that lets AI agents do your QGIS work, and checks the result for the mistakes that never show a
> L34: You need QGIS 3 or 4, and an AI agent that can run commands on your computer, such as Claude Code or Codex. A chat 
> L96: 2. **It uses QGIS's own tools.** Each step is a numbered script with the menu path beside it, so you can redo it by

## 星数曲线

```mermaid
xychart-beta
    title "abdelaalimouid/tellgis 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2027-01-01 77 → 2027-01-02 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `364e7da18479` · [字段定义](../../DATASET.md)*
