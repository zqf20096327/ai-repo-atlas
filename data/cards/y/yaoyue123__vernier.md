# yaoyue123/vernier

⭐ 15 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yaoyue123/vernier) · [官网](https://yaoyue123.github.io/vernier/) · 个人维护 · 中文 README

**给 A 股研究者的本地行情终端，集成选股、回测与 AI 研究**

以 Rust + GPUI 编写的 Windows/Linux 原生 A 股研究终端，单个便携可执行文件运行，无需 Python 或浏览器。功能覆盖实时行情与 K 线工作区、12 个选股策略、41 个回测策略、65 因子与强化学习实验，数据写入本地 SQLite 历史库。内置只读本地 REST API 与 43 工具 MCP 服务器，可将同一工作流暴露给 AI 编码客户端。DeepSeek 聊天、自然语言选股、多智能体研究与六阶段深度报告为可选功能，规则类功能无需 API key。数据来自公开东方财富与腾讯接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5,500+ A 股标的实时行情、K 线与 19 个技术指标
- 41 个回测策略、65 因子与强化学习实验，基于本地 SQLite 历史
- 43 工具本地 MCP 服务器与只读 REST API，兼容 Claude Code/Cursor/Cline
- 可选 DeepSeek 多智能体研究与六阶段深度报告

## 适用场景

- 在一个原生应用里完成 A 股选股、回测与研究，不搭建 Python 环境
- 通过 MCP 让 AI 编码工具查询行情、K 线与因子数据
- 本地保存全市场日 K 历史以复现研究
- 用多智能体生成带证据清单的个股深度报告

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Vernier·微尔 (formerly ATW) is a native A-share research terminal for Windows and Linux, built from scratch in Rust 
> L40: - **DeepSeek when you want it.** Optional AI chat, natural-language screening, multi-agent research, six-stage deep
> L41: - **Built for automation.** A read-only local REST API and a 43-tool MCP server expose the same workflows as the de

## 星数曲线

```mermaid
xychart-beta
    title "yaoyue123/vernier 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `36b2a87ab96a` · [字段定义](../../DATASET.md)*
