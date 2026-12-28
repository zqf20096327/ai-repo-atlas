# bulaofen0036-coder/TIA_Portal_Openness_MCP

⭐ 564 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/bulaofen0036-coder/TIA_Portal_Openness_MCP) · [官网](https://aeenhance.com) · 个人维护 · 中文 README

**用 MCP 客户端驱动西门子 TIA Portal 自动生成与诊断 PLC/HMI 工程**

面向 MCP 客户端的 TIA Portal V20/V21 服务端：通过自然语言工具调用创建工程、添加硬件、生成 PLC 对象（Tag/UDT/DB/SCL/LAD）与 WinCC Unified 画面，编译诊断并保存；同一 exe 兼作声明式 CLI（tia gen/patch/compile 等）。提供 239 个分层工具、S7DCL 文本格式导入导出、V21 Git 版本控制接口封装，及只读在线监控。需 Windows + .NET Framework 4.8 + TIA Portal Openness 权限组。仓库自述为引擎，作者另发行商业桌面版 TIA Assist。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 239 个工具按 L0/L1/L2 分层，默认配置列出 65 个核心工具
- 同一 exe 兼作 CLI（gen/patch/compile/describe/export 等动词），无需 MCP 客户端
- V21 Version Control Interface 将工程映射为逐块文本文件以支持 Git diff
- tia.cmd doctor 环境自检并给出逐项修复
- 生成 Openness XML 按连接的版本自动归一化导入

## 适用场景

- 用 Cursor/Claude Desktop 等客户端以对话方式生成 PLC 程序与 HMI 画面
- 将 TIA Portal 工程导出为文本并纳入 Git 版本管理
- 通过 S7DCL 文本格式做块的导出、导入与差异比较
- 编译后自动诊断并定位工程错误

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L25: Drive **Siemens TIA Portal V20 or V21** from any **MCP** client (stdio or HTTP):
> L28: all through natural-language tool calls. The bundle ships **prebuilt runtimes**,
> L151: - **239 tools** across project, hardware, PLC, HMI, and online operations,

## 星数曲线

```mermaid
xychart-beta
    title "bulaofen0036-coder/TIA_Portal_Openness_MCP 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 443 --> 575
    line [454, 458, 462, 466, 468, 471, 474, 476, 480, 484, 489, 490, 491, 496, 501, 505, 516, 519, 520, 527, 536, 541, 544, 549, 554, 560, 564]
```

2026-11-29 454 → 2026-12-28 564（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2661f4c1b9aa` · [字段定义](../../DATASET.md)*
