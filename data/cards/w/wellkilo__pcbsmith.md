# wellkilo/pcbsmith

⭐ 18 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wellkilo/pcbsmith) · [官网](https://wellkilo.github.io/pcbsmith/) · 个人维护 · 中文 README

**给 AI agent 用的文本转 PCB 引擎：YAML 描述即得可下单电路板**

pcbsmith 是一个 headless 确定性流水线：AI agent（Claude Code、Codex、Cursor 或任意 MCP 客户端）编写简短 YAML 规格后，依次执行校验、自动布局、Freerouting 布线、KiCad ERC/DRC，输出 KiCad 工程、Gerber、BOM、CPL、PDF、3D 渲染与 3D 打印外壳。面向 AI agent 与硬件开发者，适用于低风险标准板（测试治具、传感器板、MCU 载板、键盘），内置 scope 检查提示何时需要工程师，提供签核、preflight 与版本锁定机制。安装支持 pip 或纯 Docker，KiCad 9/10 为依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 规格到 DRC-clean、JLCPCB-ready 的完整流水线（布局/布线/ERC/DRC/制造文件）
- MCP server：build 工具返回渲染后的板子图像供模型查看，错误信息附具体修改建议
- 支持 2/4/6 层、双面贴装、任意外形、差分对与蛇形等长、BGA 自动扇出
- 浏览器 playground（WebAssembly 运行）可无需安装试用

## 适用场景

- 用自然语言或 YAML 描述电路，直接生成可送 JLCPCB/PCBWay 制造的板子
- 在 CI 中以 hardware-as-code 方式每次 push 产出经 DRC 检查的电路板
- 通过 MCP 让 Claude Code 等 agent 端到端生成并检查 PCB
- 把已有 KiCad 原理图导入为规格后自动布局布线

## 场景标签

 · 领域:EDA/硬件设计自动化

## 证据(README 行号)

> L5: The open-source text-to-PCB engine for AI agents — Claude Code, Codex, Cursor or any MCP client
> L26: at a time. pcbsmith is a **headless, deterministic pipeline** with a tiny input format that agents
> L42:  everywhere; an MCP server

## 星数曲线

```mermaid
xychart-beta
    title "wellkilo/pcbsmith 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `817f19799ebc` · [字段定义](../../DATASET.md)*
