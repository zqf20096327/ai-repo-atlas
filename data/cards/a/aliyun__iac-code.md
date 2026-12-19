# aliyun/iac-code

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/aliyun/iac-code) · [官网](https://aliyun.github.io/iac-code/) · 组织维护 · 中文 README

**阿里云 IaC 助手：自然语言生成 ROS/Terraform 基础设施代码**

面向云基础设施的 AI Infrastructure as Code 助手，通过自然语言交互生成与操作阿里云 ROS 和 Terraform 工作流，支持规划云架构、估算成本、操作资源栈、部署阿里云资源。提供三种形态：原生桌面应用（免 Python/pip/终端配置）、pip 安装的 CLI 与本地 Web 应用（Python 3.10+，默认 127.0.0.1:8766 回环访问），以及可下载的 Agent Skill 包接入兼容 agent。使用前需配置 LLM provider 与阿里云凭证；Windows 需安装 Git Bash 供工具执行环境使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持阿里云 ROS 与 Terraform 两类工作流
- 桌面应用免 Python/pip/终端配置，支持签名自动更新
- CLI、Web 应用、Agent Skill 三种使用形态
- 非交互模式支持 --prompt 与 stdin 一次性输入

## 适用场景

- 用自然语言生成 VPC、ECS 等阿里云基础设施代码
- 通过 agent 对话部署和操作阿里云资源栈
- 本地 Web 界面管理 IaC 项目与会话

## 场景标签

`代码生成` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3:  AI-powered Infrastructure as Code assistant for cloud infrastructure through natural language interaction. Currentl
> L47: Run `iac-code` in a terminal to start the local Web app and open your browser. On first use, configure the LLM prov
> L75: Add IaC Code to a compatible agent to plan cloud architectures, work with ROS or Terraform templates, estimate cost

## 星数曲线

```mermaid
xychart-beta
    title "aliyun/iac-code 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-20 29 → 2026-12-19 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1be3b0985317` · [字段定义](../../DATASET.md)*
