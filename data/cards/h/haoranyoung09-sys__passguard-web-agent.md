# haoranyoung09-sys/passguard-web-agent

⭐ 3 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/haoranyoung09-sys/passguard-web-agent) · [官网](https://github.com/haoranyoung09-sys/passguard-web-agent#readme) · 个人维护 · 中文 README

**给 AI agent 提供凭据隔离的安全网页自动化 Skill 与 MCP server**

基于 Playwright 构建的 AI Agent Skill 与 stdio MCP server，让 agent 在不接触密码、cookie 的前提下执行网页自动化：以紧凑 DOM 元素引用替代截图坐标循环，内置确定性代码级防护——OOB OS 原生确认对话框、基于效果的写请求拦截、域名/嵌入/认证分离、跨域污点追踪与 HMAC-SHA256 审计日志。支持 Operator-Locked 模式使策略参数对模型不可见。附带只读的诺丁汉大学 Moodle 学习工具包（课件分诊、时间线笔记、iCal 截止日期、离线转写）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个 stdio JSON-RPC 2.0 工具覆盖导航、点击、填表、下载等浏览器操作
- 高风险操作经 OOB 原生 OS 对话框人工确认，headless 环境默认拒绝
- 凭据零接触：SSO 由人工完成，会话过期时锁定全部 LLM 交互命令
- 基于合同的任务隔离：域名/写入次数/下载/临时档案均可按 contract 收窄

## 适用场景

- 让 agent 安全执行需要登录的网页操作而不暴露凭据
- 受限域名的只读网络研究与价格比较
- 诺丁汉大学学生用 agent 整理 Moodle 课件与截止日期

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L15: PassGuard Web Agent is an **AI Agent Skill**, **local browser security proxy**, and **Operator-Locked stdio MCP ser
> L23: |**`passguard-web-agent`**|`SKILL.md` (this repo)|General-purpose isolated web automation & stdio MCP server|Zero-c

## 星数曲线

```mermaid
xychart-beta
    title "haoranyoung09-sys/passguard-web-agent 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `57e5402dbb35` · [字段定义](../../DATASET.md)*
