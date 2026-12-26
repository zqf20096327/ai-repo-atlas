# Arienax/gxworks-agent

⭐ 135 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Arienax/gxworks-agent) · 个人维护 · 中文 README

**三菱 PLC 工程工具集：通过 MCP 让模型读写/生成/校验 GX Works 工程**

面向三菱 PLC 工程的 MCP 服务器与 Web 工作台：对 GX Works2（.gxw）与 GX Works3（.gx3）工程提供对象级读写、Ladder/ST/FBD/SFC 离线解析与编辑、编译与冷重开检查、Simulator 回归测试与在线监控，并含 CPU 感知知识、版本化工件与 request_key 任务恢复机制。MCP 模式接入用户自有模型（stdio 服务器），Windows 10/11 x64 提供 ZIP 免安装包；GX Works3 原生操作需本机装 GX Works3，且第三方 COM 授权未经确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP stdio 服务器接入自有模型，支持 Codex/Claude Desktop/DeepSeek Harness 等客户端
- GXW/GX3 工程离线解析、跨 POU 编辑与语义检查，无需安装 GX Works2
- GX Works3 覆盖 21 个可编程非安全 CPU 的 LD/ST 编写、编译与 Simulator3 场景
- lint_gx3_project 检查六类工业控制模式及写冲突、扫描顺序问题

## 适用场景

- 让 AI 助手通过 MCP 读取、编辑并校验现有 GX Works2/3 工程
- 离线生成与修改梯形图/ST/FBD/SFC 源后导出继续下游工作
- 用 Simulator 回归测试与断言对保存版本做改后复测

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: GXWorks Agent is an engineering toolkit for Mitsubishi PLCs. Connect your own model over MCP, or use the bundled Web
> L22: Register the full path to `gxworks-agent-mcp.exe` as a stdio server with `--mode local`. The commands below start t

## 星数曲线

```mermaid
xychart-beta
    title "Arienax/gxworks-agent 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 38 --> 143
    line [46, 49, 50, 51, 53, 54, 55, 57, 60, 63, 73, 81, 85, 88, 90, 96, 101, 107, 111, 112, 114, 121, 125, 132, 133, 135]
```

2026-11-27 46 → 2026-12-26 135（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `fe5a5beae3a6` · [字段定义](../../DATASET.md)*
