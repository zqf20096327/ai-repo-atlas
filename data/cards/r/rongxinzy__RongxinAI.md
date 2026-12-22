# rongxinzy/RongxinAI

⭐ 81 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/rongxinzy/RongxinAI) · [官网](https://www.rongxzyai.com) · 组织维护 · 中文 README

**给个人用户的桌面 AI 智能体：内置免费模型并支持本地 GGUF 运行**

基于 Electron 的开源桌面 AI 智能体（AGPL-3.0），内置无需 API key 的免费模型，并通过 llama.cpp 运行时从模型市场安装本地 GGUF 模型，可调上下文长度、GPU 分配与线程数。Agent 具备读写文件、执行命令、经 Playwright 操作浏览器的能力，可产出 PPT/Word/PDF/Excel；通过微信、企业微信、钉钉、飞书、QQ 及邮件接收任务；支持 Experts/Skills/MCP 扩展与定时任务，会话与配置本地存储，工具执行有审批模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置免费模型，无需第三方 API key 即可开始
- llama.cpp 运行时加载 GGUF 模型，可调上下文/GPU/线程
- 文件读写、命令执行与 Playwright 浏览器操作工具
- 微信/企业微信/钉钉/飞书/QQ/邮件渠道派发任务

## 适用场景

- 没有 API key 时用内置免费模型跑桌面 agent 任务
- 在自己电脑上用本地 GGUF 模型处理文件与浏览器操作
- 在微信/飞书/钉钉里直接给 agent 派活
- 配置定时循环任务并扩展 Skills/MCP 工具

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The open-source, local-first desktop AI agent — start free with a built-in model, run GGUF models locally, and assi
> L30: - 💻 **Runs local models** — browse a model marketplace, pick a GGUF model & quantization, tune context / GPU / thre
> L31: - 🛠️ **Actually does the work** — reads & writes files, runs commands, operates a browser through the Playwright co
> L32: - 💬 **Lives in your chat apps** — WeChat, WeCom, DingTalk, Feishu/Lark, QQ; plus an email (IMAP/SMTP) skill.

## 星数曲线

```mermaid
xychart-beta
    title "rongxinzy/RongxinAI 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 73 --> 173
    line [162, 163, 164, 165, 88, 81, 81]
```

2026-11-23 162 → 2026-12-22 81（-81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `87e927cbf778` · [字段定义](../../DATASET.md)*
