# Mikedev115/Aetox-Harness

⭐ 148 · Go · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Mikedev115/Aetox-Harness) · [官网](https://mikedev115.github.io/Aetox-landing/) · 个人维护 · 中文 README

**让 AI 在本地电脑实际干活的 agent 工作环境（harness）**

Aetox harness 是运行在用户电脑上的 agent 环境：提供真实终端、真实浏览器与文件编辑，读取项目后规划分步执行，跑项目自身测试并如实报告未验证部分后才算完成。上下文架构将记忆按节点拆分、技能与 MCP 工具仅保留名称索引，按需加载完整内容以节省 token。面向需要自动化办公与编码的终端用户与开发者，支持自带模型或本地运行模型，提供 Windows 安装包、CLI 与 Linux 支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分步执行并自检：跑测试、读语言服务器报错、回放构建页面
- 上下文按节点与索引管理，工具 token 成本最高降 10 倍
- 内置 54 个技能、37 个 /commands、152 个 MCP 服务器索引
- 输出真实文件：按泰/英/中文页面标准生成文档与可继续编辑的表格

## 适用场景

- 让 agent 在真实项目里改代码、跑测试、修 bug
- 会议录音转写并生成带时间戳与行动项的纪要文件
- 自动生成符合 GB/T 9704-2012 或泰国标准的公文页面
- 驱动浏览器做调研并产出对比表格文件

## 场景标签

`GUI 自动化` `AI 助手` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L7: Aetox harness is the environment that lets AI actually work on your computer — it reads the project, plans, then wor
> L61:  Windows 10+ · Linux (Ubuntu 22.04+, Debian 12+) · x64 · Free to use · Bring your own model, or run one locally for
> L101: - *"2 hours of meeting audio, summarise it"* — transcribes → splits topics and decisions with the minute each was 

## 星数曲线

```mermaid
xychart-beta
    title "Mikedev115/Aetox-Harness 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 46 --> 157
    line [55, 111, 119, 122, 124, 125, 126, 125, 126, 127, 129, 130, 140, 141, 142, 144, 145, 148]
```

2026-11-07 55 → 2026-12-07 148（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `347d02e90ab6` · [字段定义](../../DATASET.md)*
