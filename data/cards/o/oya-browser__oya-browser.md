# oya-browser/oya-browser

⭐ 7 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/oya-browser/oya-browser) · [官网](https://oyabrowser.com) · 组织维护

**面向医疗等合规场景的 AI agent 浏览器，任务可录制并无需模型回放**

为 AI agent 提供的浏览器产品，含桌面版、云端与自托管三种形态，自述符合 HIPAA 要求并提供防篡改审计记录。核心机制是 agent 用自然语言完成任务一次后，步骤被保存为 playbook，可确定性回放且不调用模型；页面变化时由 agent 修复单个步骤。提供 control plane、Web 控制台、CLI 与 TypeScript/Python SDK，社区版可 Docker/Kubernetes/ECS/GKE 部署；HIPAA 合规与 BAA 归 Oya Cloud 与企业版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务录制为 playbook 后无模型确定性回放，页面变化时逐步修复
- 每个浏览器暴露 CDP 端点（兼容 Playwright/Puppeteer）与 MCP 端点
- personas 绑定指纹、cookie 与代理实现跨会话持久身份
- 支持 Docker 自托管、Oya Cloud、Browserbase、Steel、Anchor、Browser Use 等多种浏览器运行位置

## 适用场景

- 让 coding agent（Claude Code/Codex）使用受管控的浏览器完成网页任务
- 医疗等受监管行业的自动化流程留审计记录
- 把一次性成功的网页操作固化为可重复回放的流程
- 用 Playwright 等 CDP 客户端连接托管浏览器做自动化

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: Oya Browser is a HIPAA-compliant browser for healthcare and regulated work: an AI browser on your
> L49: - **Provider choice.** The same API runs browsers on your own Docker hosts, Oya Cloud,
> L195: session. Oya writes the local configuration for an MCP server named `oya-browser` at

## 星数曲线

```mermaid
xychart-beta
    title "oya-browser/oya-browser 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2027-01-01 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a171b4e50654` · [字段定义](../../DATASET.md)*
