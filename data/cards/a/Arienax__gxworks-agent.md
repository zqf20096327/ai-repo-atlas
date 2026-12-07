# Arienax/gxworks-agent

⭐ 60 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/Arienax/gxworks-agent) · 个人维护 · 中文 README

**三菱 PLC 工程的 MCP 工具与 AI 工作台**

面向三菱 PLC 工程流程的 MCP 服务器与可选 Web 工作台：读取项目上下文、按 CPU 检索指令事实与手册证据、执行确定性静态检查，并驱动 GX Works2 原生操作。支持 Ladder、ST、FBD 的生成与离线 .gxw 编辑，SFC 的受控编辑，版本化保存、编译、冷重开与诊断。用户通过任意 MCP 客户端接入自己的模型进行规划、生成与验证；Windows 10/11 x64 提供 MCP 与 Web 发行包，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器可独立运行，接入 Codex、Claude Desktop、DeepSeek Harness 等客户端
- 离线检查、编辑与保存 .gxw 文件，无需安装或启动 GX Works2
- 按 CPU 型号限定指令支持的模型目录与能力检查
- 持久原生会话在单个 GX Works2 进程内执行多步编辑、编译与地址查询

## 适用场景

- 用自然语言描述需求并生成 Ladder/ST/FBD 工程候选
- 离线检查和修改现有 .gxw 项目并保存新版本
- 通过 GX Simulator2 与监控进行仿真测试后再交付到 PLC
- 为 FX/Q/L 系列 CPU 维护带版本记录的工程产物

## 场景标签

`编码 Agent` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  MCP engineering tools and an AI workbench for Mitsubishi PLC workflows.
> L27: Connect any MCP client—such as Codex, Claude Desktop, or the DeepSeek Harness plugin—to use the engineering tools w

## 星数曲线

```mermaid
xychart-beta
    title "Arienax/gxworks-agent 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 5 --> 65
    line [10, 25, 27, 30, 31, 32, 33, 34, 35, 37, 39, 41, 46, 49, 50, 51, 53, 54, 55, 57, 60]
```

2026-11-07 10 → 2026-12-07 60（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `1eaa8c99735a` · [字段定义](../../DATASET.md)*
