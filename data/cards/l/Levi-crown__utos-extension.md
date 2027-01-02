# Levi-crown/utos-extension

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Levi-crown/utos-extension) · 个人维护

**浏览器侧边栏扩展：让 ChatGPT/Gemini/本地模型操作当前页面**

面向 Chrome、Edge 等 Chromium 浏览器的侧边栏扩展（Manifest V3 + Node.js + MCP），让 AI 读取、点击、输入当前打开的页面：截图自检、真实鼠标键盘输入、填表、下拉选择、多标签管理、读取控制台与请求等。支持 ChatGPT 账号、Google 账号（经 Antigravity CLI）、多家 API key 或本地 OpenAI 兼容服务器，也可经 MCP 交由 Claude Code/Codex 等应用控制浏览器。默认 Ask first 审批模式，屏蔽银行与登录页，不填密码字段。提供一键安装脚本，PolyForm Strict 许可，个人使用免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取/点击/输入页面（含 iframe），每步附带截图供 AI 自检
- 支持 ChatGPT 账号、Google 账号、API key 与本地模型四种接入
- MCP 连接器与 MCP 模式：由 Claude Code/Codex 等应用驱动浏览器
- Ask first/Auto 审批模式、密码字段屏蔽与银行站点屏蔽等安全机制

## 适用场景

- 让 AI 代我填写订单表单并在提交前确认
- 用自然语言让 AI 搜索并总结当前打开的网页
- 通过 MCP 让 Claude Code/Codex 操作浏览器页面

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A side panel for Chrome, Edge and other Chromium browsers that lets your AI see, click and type in the page you hav
> L36: Most open source browser agents need an API key, which is billed separately from a Google AI or ChatGPT subscriptio
> L134: |MCP mode|Claude Code, Codex or another AI app that supports MCP, with the plan you have there. Paste the command 

## 星数曲线

```mermaid
xychart-beta
    title "Levi-crown/utos-extension 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `a09aee96ecda` · [字段定义](../../DATASET.md)*
