# Ayush1222222/skillask

⭐ 4 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Ayush1222222/skillask) · [官网](https://ayush1222222.github.io/skillask/) · 个人维护

**编码 agent 动工前追问缺失需求的工具，可本地开源模型运行**

SkillAsk 以 MCP 服务器或 Windows 应用的形式接入编码 agent：在 agent 执行请求前，逐条追问用户遗漏的细节（使用者、频率、故障处理），置信度达 80% 即停止提问；随后从自带 440 技能库或 GitHub 匹配技能，或按回答生成技能，与请求一并交给 agent。支持无 key 运行（内置 Qwen 本地模型），也可配置自有 API key。README 自述其自测结果：提问环节有帮助，技能对日常编码未见提升；Windows 版未签名，首次启动下载约 2.7 GB 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP 服务器形式接入 Claude Code、Cursor 等编码工具
- 逐条追问缺失需求，置信度 80% 停止提问
- 内置 440 技能库，可匹配或按回答生成技能
- 无 key 可运行，内置开源模型本地执行

## 适用场景

- 让 Claude Code 在写代码前先澄清我的需求
- 本地离线环境下给 agent 补需求澄清环节
- 为团队沉淀可复用的 agent 技能页

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L45: ## Add it to your coding agent
> L31: A **skill** is a page of instructions that an agent reads before it starts. SkillAsk needs no key, but you can use 

## 星数曲线

```mermaid
xychart-beta
    title "Ayush1222222/skillask 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3719ef254f01` · [字段定义](../../DATASET.md)*
