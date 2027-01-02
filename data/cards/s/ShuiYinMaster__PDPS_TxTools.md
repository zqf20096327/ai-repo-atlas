# ShuiYinMaster/PDPS_TxTools

⭐ 19 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ShuiYinMaster/PDPS_TxTools) · 个人维护 · 中文 README

**给 PDPS 焊接仿真工程师的 C# 插件集，含 AI 场景查询**

基于 Tecnomatix.Engineering SDK 的 Process Simulate 插件集合，覆盖焊接路径规划（RRT、顺序优化）、焊点可达性与限位检查、焊点分配与镜像、几何建模、CATIA/Excel/DXF 交付等。AI 部分通过 TxAgent 提供场景查询、代码执行与配方生成，支持多种模型端点与本地 Ollama；McpBridge 以 stdio 桥接外部 MCP 客户端调用 PS 工具。运行依赖 Process Simulate 2402 与本机 PS SDK，SDK DLL 不随仓库分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AutoPath/RobotReachabilityChecker 提供焊接路径规划与可达性检查
- TxAgent 支持场景查询、代码执行与可复用 Markdown 配方
- McpBridge 通过 stdio 桥接外部 MCP 客户端到 PDPS 实例
- 覆盖 CATIA/Excel/3DXML/DXF 多格式交付

## 适用场景

- 为车身焊接工艺生成进出枪点和过渡路径
- 批量检查机器人焊点可达性与关节余量
- 把验证过的重复操作保存为配方在界面复用
- 让外部 MCP 客户端查询和操作 PDPS 场景

## 场景标签

 · 领域:工业仿真/机器人离线编程

## 证据(README 行号)

> L7: 面向 **Siemens Tecnomatix Process Simulate（PDPS）** 的 C# 插件集合，把焊接路径规划、机器人检查、焊点编辑、几何建模和 CATIA / Excel 交付串成日常工程流程；也可通过 **
> L58: |TxAgent|在线模型需配置端点和 Key，本机模型可使用 Ollama，`run_python` 需可用 Python 环境|
> L147: |AI 与配方|TxAgent|进程内 AI、场景工具、C# / Python 配方与多实例协作|

## 星数曲线

```mermaid
xychart-beta
    title "ShuiYinMaster/PDPS_TxTools 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-17", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-12-03 15 → 2027-01-02 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `281c68c4637b` · [字段定义](../../DATASET.md)*
