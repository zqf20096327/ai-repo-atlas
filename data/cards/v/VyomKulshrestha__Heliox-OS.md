# VyomKulshrestha/Heliox-OS

⭐ 71 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/VyomKulshrestha/Heliox-OS) · [官网](https://www.helioxos.dev/) · 个人维护

**桌面 AI agent：自然语言驱动电脑执行并审批与回滚**

MIT 许可的本地优先桌面应用，覆盖 Windows、macOS 与 Linux。将打字或语音请求转成经校验的执行计划：每步带权限等级与风险评分，风险步骤需人工批准，可由第二个模型与安全审查者复核计划。提供每步可否撤销的标注、按任务回滚文件/剪贴板/环境变量等变更、签名任务回执校验，以及自选可读取应用的数据控制。支持自带 API key、订阅登录或通过 Ollama 与内置 llama.cpp 运行本地模型；语音识别与语音输出在本机运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计划先于执行：权限分级、风险评分与人工/模型审批门
- 每步标注可否撤销，任务级回滚文件、剪贴板、环境变量等变更
- 签名任务回执，可用一条命令从 daemon 包校验
- 162 类动作声明，支持文本、语音、手势、视线等多输入通道

## 适用场景

- 用自然语言让 agent 代为操作桌面与文件任务
- 在高风险自动化前强制人工审批与事后回滚
- 用本地模型与本地语音识别做不依赖云端的桌面助手
- 通过 MCP 客户端向桌面 agent 下发任务

## 场景标签

`GUI 自动化` `AI 助手` `多模态` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Tell Heliox what you want done on your computer. It shows the plan, has it checked before it acts, and can put
> L75: Heliox OS is an MIT-licensed, local-first desktop agent for Windows, macOS, and Linux. It translates typed or spoke
> L96: - **Runs locally by default:** the daemon, action execution, preferences, audit stores, and supported local models 

## 星数曲线

```mermaid
xychart-beta
    title "VyomKulshrestha/Heliox-OS 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-01", "2027-01-02"]
    y-axis "stars" 69 --> 72
    line [71, 70, 71, 71]
```

2026-12-03 71 → 2027-01-02 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d08da263825a` · [字段定义](../../DATASET.md)*
