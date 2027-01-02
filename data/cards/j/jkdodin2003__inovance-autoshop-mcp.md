# jkdodin2003/inovance-autoshop-mcp

⭐ 82 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jkdodin2003/inovance-autoshop-mcp) · 个人维护 · 中文 README

**给汇川 AutoShop PLC 工程提供无头 MCP 服务与 AI 编程技能**

以 BYOI（自备安装）方式运行的 .NET 8 无头 MCP 服务、CLI 与 Agent Skill：运行时动态加载用户本地已装的 AutoShop 原生引擎（编译器 DLL 与 LLVM StLang/ld.lld），对外提供 22 个工具、3 个资源、3 个提示，覆盖 H5U/Easy/H3U 等 50+ 机型的工程创建、IEC 61131-3 类型与 POU 编写、EtherCAT/脉冲运动轴配置、原生编译及 HMI 标签导出。范围仅限离线工程与编译，不含在线下载/监控与仿真；须在 Windows 上预装 AutoShop V4.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个 MCP 工具 + 3 资源 + 3 提示，供外部 AI agent 调用工程编写与编译
- BYOI 架构：仓库不分发厂商二进制，运行时加载本地 AutoShop 引擎
- 支持 H530/H123U 双架构 50+ 机型与 MC_Power/MC_Home 等 MC_* 运动指令
- HMI 标签导出为 Weintek EBPro CSV、InoTouch/AutoShop CSV 或 JSON

## 适用场景

- 让 Claude Code/Cursor 等 agent 直接生成并编译汇川 PLC 工程
- 多轴伺服取放、恒压供水、分拣包装线等工程模板复用
- 批量导出 HMI 变量表并计算 Modbus 映射地址

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: Zero-GUI headless **Model Context Protocol (MCP)** server, CLI, and Agent Skill for **Inovance (汇川技术) AutoShop** PL
> L16: - **22 MCP Tools + 3 MCP Resources + 3 MCP Prompts** so any external AI agent can discover live CPU instructions, a
> L56: 3. **Inovance AutoShop V4.10+** installed locally (verified on **AutoShop V4.12.0.3**).

## 星数曲线

```mermaid
xychart-beta
    title "jkdodin2003/inovance-autoshop-mcp 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 69 --> 83
    line [70, 71, 79, 82, 82]
```

2026-12-27 70 → 2027-01-02 82（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8de12b827fcf` · [字段定义](../../DATASET.md)*
