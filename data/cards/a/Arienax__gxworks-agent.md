# Arienax/gxworks-agent

⭐ 148 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Arienax/gxworks-agent) · [官网](https://github.com/Arienax/gxworks-agent) · 个人维护 · 中文 README

**让 AI 智能体解析、生成、编译与调试三菱 PLC 工程**

面向三菱 PLC 工程的 MCP 工具链，支持 GX Works2 (.gxw) 与 GX Works3 (.gx3) 工程的离线解析、跨语言编辑（Ladder/ST/FBD/SFC）、语义检查、编译、Simulator2/3 回归测试与仿真监控。用户通过 MCP 客户端（Codex、Claude Desktop、DeepSeek Harness 等）接入自有模型，或使用打包的 Web 工作台进行 Direct 生成与设计评审。离线能力无需安装 GX Works2；原生编译、CSV 导入导出等操作需 Windows 上的本地许可安装。提供 Windows x64 ZIP 发行包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP stdio 服务向 Codex、Claude Desktop、DeepSeek Harness 等客户端暴露 PLC 工程工具
- 离线解析与编辑 .gxw/.gx3，无需安装 GX Works2，保留未知记录
- Simulator2 回归测试（逐步激励、断言、trace 回放）与 Simulator3 多步场景覆盖 21 个非安全 CPU
- lint_gx3_project 检查六类工业控制模式与写入冲突、扫描顺序问题

## 适用场景

- 在 Claude Desktop/Codex 等智能体中读取、修改并保存三菱 PLC 工程
- 对已存 Ladder 版本做 Simulator2 回归测试与在线监控
- 离线检查与迁移 FX3→FX5、Q/L→iQ-R 的程序
- 在本地 GX Works3 安装上编译、冷重开并导出 .gx3

## 场景标签

`编码 Agent` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: GXWorks Agent is an engineering toolkit for Mitsubishi PLCs. Connect your own model over MCP, or use the bundled Web
> L17: |`GXWorks-Agent-MCP-windows-x64.zip`|Connecting MCP clients such as Codex, Claude Desktop, or DeepSeek Harness|`gxw
> L44: Launch `GXWorks-Agent-Launcher.exe` from the Full package and select a port. Configure a model under **Settings → M

## 星数曲线

```mermaid
xychart-beta
    title "Arienax/gxworks-agent 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 42 --> 157
    line [51, 53, 54, 55, 57, 60, 63, 73, 81, 85, 88, 90, 96, 101, 107, 111, 112, 114, 121, 125, 132, 133, 135, 140, 148]
```

2026-12-01 51 → 2026-12-30 148（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `1ba3c100ace0` · [字段定义](../../DATASET.md)*
