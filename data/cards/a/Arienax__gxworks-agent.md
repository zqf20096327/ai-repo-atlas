# Arienax/gxworks-agent

⭐ 151 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Arienax/gxworks-agent) · [官网](https://github.com/Arienax/gxworks-agent) · 个人维护 · 中文 README

**让 AI 智能体读取、生成、编辑、编译与仿真测试三菱 PLC 工程的 MCP 工具链**

面向三菱 MELSEC PLC 的开源 MCP 服务器与工具链：直接读写 GX Works2 (.gxw)、GX Works3 (.gx3) 与 Simple Motion (.pcw) 原生工程，覆盖梯形图、ST、FBD、SFC 语言，提供解析、静态检查、设备追踪、原生编译、新进程重开验证与 GX Simulator2/3 场景测试；含 89 册官方手册的按需 PDF 检索与 Git 可审阅的文本 diff 导出。通过 stdio MCP 接入各类 AI agent 客户端；明确声明不操作物理 PLC，现场硬件仅限只读 Web 监控。提供 Windows x64 发布包与源码运行方式。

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

- 直接读写 .gxw/.gx3/.pcw 原生工程文件，保留未触及 POU、注释与布局
- 通过 MCP 暴露检查、编辑、编译、重开、仿真测试等工具，可接入任意 stdio 客户端
- GX Simulator2/3 官方仿真验证与故障注入、互锁静态检查
- 内置 89 册三菱官方手册的按需 PDF 页检索

## 适用场景

- 让 AI agent 检查与排查不熟悉的三菱 PLC 工程文件
- 对生成的梯形图/ST 程序做编译与仿真器自动化验证
- 对项目版本差异导出 Git 可审阅的 diff 评审
- 跨代 CPU 设备错误在编译前做静态预检

## 场景标签

`编码 Agent` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: **Open-source AI engineering toolchain and MCP server for Mitsubishi MELSEC PLC programming, troubleshooting, and au
> L9: GXWorks Agent brings AI-assisted PLC programming and local engineering verification to native **GX Works2** (`.gxw`)

## 星数曲线

```mermaid
xychart-beta
    title "Arienax/gxworks-agent 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 45 --> 160
    line [54, 55, 57, 60, 63, 73, 81, 85, 88, 90, 96, 101, 107, 111, 112, 114, 121, 125, 132, 133, 135, 140, 148, 151, 151]
```

2026-12-03 54 → 2027-01-01 151（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a45477f2c5ee` · [字段定义](../../DATASET.md)*
