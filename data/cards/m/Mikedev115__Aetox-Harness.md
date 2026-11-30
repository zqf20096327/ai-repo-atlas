# Mikedev115/Aetox-Harness

⭐ 142 · Go · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/Mikedev115/Aetox-Harness) · [官网](https://mikedev115.github.io/Aetox-landing/) · 个人维护 · 中文 README

**让 AI 在本机真实终端/浏览器/项目中执行并自查工作的桌面代理环境**

Aetox harness 是一个运行在本机的代理环境：读取项目文件后制定计划，操作真实终端、浏览器与 git，生成 .docx/.xlsx/.pptx 文档并在宣布完成前运行测试自查。上下文按节点与索引拆分，工具与技能仅保留名称，按需加载细节以降低 token 消耗。数据保存在本机，模型自备（可连接在线账号或本地模型）。通过 Microsoft Store、Windows 安装包、Scoop、portable zip 及 Linux 发行，附 CLI。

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

- 读取-计划-执行-自查的五步任务流程，支持中途停止与查看每步
- 上下文架构：记忆拆节点建索引，工具按需加载，token 成本最多降 10×
- 支持 SKILL.md 自定义技能、prompts/ 自定义命令、打包分发技能/agents/MCP 服务器
- 按语言页面标准（TH/GB-T 9704-2012 等）生成并打印校验文档

## 适用场景

- 让代理读取项目并完成修复 bug、跑测试、写迁移等开发任务
- 把会议录音转成带时间戳的纪要与行动项文件
- 生成符合 Thai/中文/English 页面标准的报价单、函件与报告
- 驱动浏览器跨页面调研并输出对比表格

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Aetox harness is the environment that lets AI actually work on your computer — it reads the project, plans, then wor
> L43: **The system makes the model write better code** — that is the only thing we sell for code, not the model's own
> L61:  Windows 10+ · Linux (Ubuntu 22.04+, Debian 12+) · x64 · Free to use · Bring your own model, or run one locally for

## 星数曲线

```mermaid
xychart-beta
    title "Mikedev115/Aetox-Harness 星数(近 21 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 47 --> 150
    line [78, 83, 84, 86, 94, 55, 111, 119, 122, 124, 125, 126, 125, 126, 127, 129, 130, 140, 141, 142, 142]
```

2026-10-28 78 → 2026-11-30 142（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bdea01d72165` · [字段定义](../../DATASET.md)*
