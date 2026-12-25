# SUNNATBEE/sunnatbeeCLI

⭐ 21 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/SUNNATBEE/sunnatbeeCLI) · [官网](https://github.com/SUNNATBEE/sunnatbeeCLI) · 个人维护

**面向学习者的终端 AI CLI 启动器：一条命令安装并运行 47 个 AI 编码代理**

Aidevix CLI 是一个 bash 编写的交互式启动器：输入 aidevix 后弹出由 fzf 驱动的菜单，列出 47 个终端 AI CLI 代理（Claude Code、Codex、Gemini CLI、Aider、Ollama 等），选中后若未安装则自动安装并启动。README 明确说明它只负责安装与启动，不提供 API key，被启动的 CLI 均为第三方产品，部分需付费或订阅。支持 bash/zsh/cmd/PowerShell（Windows 经 Git Bash），提供使用统计（仅本地）、自动更新、--doctor 环境检查、--free 过滤免费代理等功能，主要面向初学者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装并从菜单启动 47 个 AI CLI 代理
- 选中的 CLI 未安装时自动安装，并显示各代理所需登录方式（API key/浏览器登录/订阅/免费）
- 提供 --doctor 环境检查、--update 批量更新、--free 免费代理过滤
- 支持 bash/zsh/cmd/PowerShell，Windows 经 Git Bash 运行

## 适用场景

- 初学者一条命令试用多种终端 AI 编码代理
- 无需记忆各 CLI 的安装命令，统一菜单启动
- 在一台新电脑上快速配置并检查 AI CLI 开发环境

## 场景标签

 · 领域:开发者工具/AI CLI 管理

## 证据(README 行号)

> L40: **Aidevix CLI** — terminaldagi 47 ta top AI CLI agentini (Claude Code, Codex,
> L48: > ⚠️ **Aidevix nima — va nima EMAS.** Aidevix faqat **ishga tushirgich (launcher)**:
> L60: |🎛️|**Yagona `aidevix` menyusi**|47 ta top AI CLI bitta interaktiv ro'yxatda (status + preview)|

## 星数曲线

```mermaid
xychart-beta
    title "SUNNATBEE/sunnatbeeCLI 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-23 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cc2a8b733703` · [字段定义](../../DATASET.md)*
