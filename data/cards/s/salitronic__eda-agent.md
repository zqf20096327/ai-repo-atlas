# salitronic/eda-agent

⭐ 454 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/salitronic/eda-agent) · [官网](https://salitronic.com/eda-agent) · 个人维护

**让 AI 驱动 Altium Designer 在线编辑设计的 MCP 服务器**

以 MCP 服务器形式提供的 EDA 自动化桥接层：AI 客户端通过基于文件的 IPC 与 Altium Designer 的 DelphiScript 轮询循环通信，可读取并就地修改当前打开的设计。默认后端提供约 650 个工具，覆盖原理图、PCB、元件库、项目操作与设计审查，另支持 KiCad 和 EasyEDA Pro 作为可选后端。附带 Altium 内状态窗口与本地 Web 审查仪表盘；README 标注项目处于实验阶段，部分工具未充分测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 约 650 个工具覆盖原理图、PCB、库、项目与设计代理操作
- 通过 DelphiScript 轮询循环与文件 IPC 实现对打开设计的实时就地编辑
- 31 项 design-lint 审计检查与 8-12 项读取打包的设计审查快照
- 支持 KiCad 与 EasyEDA Pro 作为附加后端，启动时选择

## 适用场景

- 从文字规格生成原理图并输出 Gerber、BOM 等制造文件
- 对当前打开的设计做对话式审查与guided 重构
- 批量放置与修改 PCB 对象以缩短多对象编辑耗时
- 运行 SPICE 仿真前检查元件模型就绪状态

## 场景标签

`编码 Agent` `代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: MCP server that lets an AI (or any MCP-compatible client) **interact with a live Altium Designer session**, with KiC
> L43: This is **not** a batch tool that opens a project, runs a script, and exits. It's a live connection for as long as 

## 星数曲线

```mermaid
xychart-beta
    title "salitronic/eda-agent 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 316 --> 466
    line [328, 340, 349, 355, 357, 364, 365, 370, 373, 379, 382, 390, 392, 393, 401, 405, 406, 411, 418, 422, 429, 435, 441, 447, 454, 454]
```

2026-11-08 328 → 2026-12-08 454（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `94a038ba10ae` · [字段定义](../../DATASET.md)*
