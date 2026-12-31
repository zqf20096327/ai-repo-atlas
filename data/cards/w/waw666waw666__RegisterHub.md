# waw666waw666/RegisterHub

⭐ 1,020 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/waw666waw666/RegisterHub) · [官网](https://waw666waw666.github.io/registerhub-demo/) · 个人维护 · 中文 README

**账号注册自动化框架：AI Agent 自动为各站点编写并运行注册适配器**

基于 Python 标准库与 Playwright 的账号生命周期自动化框架，提供零 Docker 的 Web 工作台（Studio）与 CLI。内置流式 AI Agent：用户粘贴目标注册 URL 后，Agent 按计划拆解、协议探测/HAR 分析、AST 校验写适配器、单线程实跑与核验的链路闭环生成 `sites/<name>.py`。配套内置加密邮箱池（Outlook OAuth2/iCloud/IMAP）与代理池（静态/住宅/API 提取）、OpenCV 滑块求解，以及 AGENTS.md/CLAUDE.md 供外部 AI IDE 配置环境。主仓库零商业站点硬编码，Apache 2.0 协议，另有商业版 Pro 提供并发调度与打码 API 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 29 项工具的流式 AI Agent，支持 OpenAI/Anthropic/Gemini 原生 REST 四协议与多模态识图
- 内置加密邮箱池（Outlook OAuth2/iCloud/IMAP）与代理池（含出口 IP 纯净度打分）
- 纯 Python 标准库驱动，零 Docker/Node.js，Web 工作台一键启动
- 配套 6 个独立开源实战派生仓库与离线靶场 demo

## 适用场景

- 在授权环境下为测试站点自动生成注册流程适配器
- 统一管理注册用邮箱池与代理池并测活打分
- 用 AI IDE 一句话完成环境探测、写站与验收
- 通过 Web 看板追踪 LLM Token 消耗与调用日志

## 场景标签

`浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L4:  A zero-dependency Studio workbench, autonomous streaming AI Agent, and deterministic automation framework for unive
> L62: - **真能自主跑通新站的内置流式 AI Agent**：
> L164: 主仓库保持 **100% 纯净（零商业站点硬编码）**，开箱自带 `demo`（离线 Base64 靶场）、`automation_exercise`（公开多步测试靶场）和 `_template` 标准模板。

## 星数曲线

```mermaid
xychart-beta
    title "waw666waw666/RegisterHub 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 376 --> 1078
    line [434, 441, 450, 458, 459, 460, 466, 482, 487, 496, 500, 503, 508, 509, 513, 525, 532, 536, 545, 549, 709, 853, 943, 979, 988, 1008, 1020]
```

2026-12-02 434 → 2026-12-31 1,020（+586）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b60f1be8c200` · [字段定义](../../DATASET.md)*
