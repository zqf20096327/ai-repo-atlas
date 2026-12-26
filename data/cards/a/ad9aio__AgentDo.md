# ad9aio/AgentDo

⭐ 3 · PowerShell · 推送 2026-12-25 · [GitHub](https://github.com/ad9aio/AgentDo) · [官网](https://ad9.ai) · 组织维护 · 中文 README

**桌面工具：一键安装与修复 Claude Code 等 22 个 AI 工具**

面向 Windows 与 macOS 的免费桌面应用，解决 Claude Code、Codex 等 AI 编码工具装不上、连不上的问题。机制包括：一键安装（含自动补装 Node.js）、连接诊断（读取工具当前设置，指出密钥被拒、地址错误、代理失效等原因）、修改设置前自动备份并支持一键回滚、读取本地会话文件生成离线用量报告。密钥存于系统凭证库，本地密钥不外传；云 AI 助手与模型用量配额属付费功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装 22 个 AI 工具（Windows 13 个、macOS 6 个），缺 Node.js 时自动补装
- 连接诊断：定位密钥、地址、代理等故障并以平实语言说明
- 修改设置前保存备份，支持 1 秒回滚
- 离线读取会话文件生成模型用量报告，不上传

## 适用场景

- Claude Code 或 Codex 安装失败或连不上时排查原因
- 一次操作在多台机器上装好 AI 编码工具
- 统计各 AI 工具的 token 用量

## 场景标签

 · 领域:开发者工具/AI 工具管理

## 证据(README 行号)

> L3:  Claude Code or Codex won’t install or connect? AgentDo helps you fix it.
> L60: AgentDo works with 22 AI tools.
> L39: The check looks at the settings Claude Code and Codex use now: a key that is rejected, a wrong address, a proxy tha

## 星数曲线

```mermaid
xychart-beta
    title "ad9aio/AgentDo 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c044a05c5a4c` · [字段定义](../../DATASET.md)*
