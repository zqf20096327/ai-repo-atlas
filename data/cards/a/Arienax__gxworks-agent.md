# Arienax/gxworks-agent

⭐ 154 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Arienax/gxworks-agent) · [官网](https://github.com/Arienax/gxworks-agent) · 个人维护

**让 AI agent 解析、生成、编译与测试三菱 PLC 工程的 MCP 工具链**

面向 Mitsubishi MELSEC PLC 的工程工具链与 MCP server：直接读写原生 .gxw/.gx3/.pcw 文件，覆盖梯形图、ST、FBD、SFC 语言，提供多 POU 解析、静态检查、设备追踪、SVG 预览、原生命译调用与 GX Simulator2/3 仿真场景执行，并附 89 份官方手册检索与 Git 可审阅的文本 diff 导出。通过 stdio MCP 接入 Codex、DeepSeek Harness、Gemini CLI、Cursor 等 agent 客户端。明确声明不操作物理 PLC，现场写入不在支持范围；Windows x64 提供 Release，也可从 main 源码运行。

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

- 直接读写原生 .gxw/.gx3/.pcw，保留未触及的 POU、注释与布局
- 接入 GX Simulator2/3 做仿真测试与故障注入验证
- 21 种 iQ-F/iQ-R CPU 与 FX/Q/L 的 LD/ST/FBD 编译矩阵验证记录
- 89 份官方手册的按需 PDF 页检索

## 适用场景

- 让 AI agent 检查并修改既有 GX Works2/3 工程
- 编译前用静态预检发现跨代设备的指令错误
- 用官方模拟器运行故障注入与互锁测试场景
- 导出 Git 可审阅的工程差异供团队评审

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: **Open-source AI engineering toolchain and MCP server for Mitsubishi MELSEC PLC programming, troubleshooting, and au
> L9: GXWorks Agent brings AI-assisted PLC programming and local engineering verification to native **GX Works2** (`.gxw`)
> L43: ## Executable read-only MCP example

## 星数曲线

```mermaid
xychart-beta
    title "Arienax/gxworks-agent 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 45 --> 160
    line [54, 55, 57, 60, 63, 73, 81, 85, 88, 90, 96, 101, 107, 111, 112, 114, 121, 125, 132, 133, 135, 140, 148, 151, 151]
```

2026-12-04 54 → 2027-01-02 151（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dc4c8e700303` · [字段定义](../../DATASET.md)*
