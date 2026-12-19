# loophalt/hukix

⭐ 26 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/loophalt/hukix) · [官网](https://hukix.dev) · 组织维护

**终端编码 Agent：一个提示词生成 SEO 就绪的网站或应用**

以 Python 3.9+ 标准库实现的终端编码 Agent，工作流为计划→脚手架→写文件→运行构建→自动修复错误→Loophalt 安全扫描→SEO 审计，关键/高危发现回灌修复循环。支持 Anthropic、任意 OpenAI 兼容端点或经 Ollama 运行本地模型。提供 14 个工具（文件操作、shell、网页读取、站点画像、定时自动化）、检查点回滚、会话保存/恢复、MCP 服务器声明与上下文裁剪；不自行驻留进程，定时任务依赖外部 cron/systemd 触发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单提示词完成计划、脚手架、构建、自修复、安全扫描的闭环流程
- 零依赖：仅用 Python 3.9+ 标准库，可经 Ollama 免 key 运行本地模型
- 内置 Loophalt 安全扫描与 SEO 审计，发现项进入修复循环
- 支持自定义 slash 命令、检查点回滚与定时自动化（cron 触发）

## 适用场景

- 一句话生成带 SEO 元数据（Open Graph、JSON-LD、sitemap）的落地页
- 在终端交互式会话中让 Agent 代为修改项目代码
- 用本地开源模型免 API key 在本机运行编码 Agent
- 设置定时自动化任务（如定期检查并合并通过验证的 PR）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Nexvora is a terminal coding agent (Claude Code-style) built around one
> L62: nexvora "build a landing page for a bakery"   # one-shot: plan → scaffold → build → scan

## 星数曲线

```mermaid
xychart-beta
    title "loophalt/hukix 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 28
    line [4, 8, 18, 19, 21, 26, 25, 26, 26]
```

2026-12-06 4 → 2026-12-19 26（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a4c62b814970` · [字段定义](../../DATASET.md)*
