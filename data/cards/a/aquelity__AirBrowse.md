# aquelity/AirBrowse

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/aquelity/AirBrowse) · [官网](https://aquelity.com) · 个人维护 · 中文 README

**为 AI Agent 提供低 Token 浏览器自动化 MCP 服务器**

基于 Playwright 的 MCP 服务器，供 Claude Code、Cursor 等 AI 客户端接入执行浏览器任务。核心机制：本地 DOM 蒸馏过滤无关页面载荷、多步轮次压缩（一次分发多步操作本地排队执行）、确定性快速路径（规则命中时零 AI 调用），歧义控件才回退到可选的第三层决策模型。支持纯本地 127.0.0.1 无密钥模式与本地 Chrome 扩展模式。不适合像素级视觉回归测试与对抗性大规模抓取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 DOM 蒸馏过滤无关页面载荷，仅返回 KB 级结构化数据
- browser_run_steps 多步轮次压缩，本地队列顺序执行
- 规则命中的确定性快速路径零 AI 调用，歧义控件触发 Ambiguity Handoff
- 纯本地 127.0.0.1 无密钥模式与 Chrome 扩展接入已登录标签页

## 适用场景

- 让 Claude Code/Cursor 等客户端自动化后台表单与 SaaS 工作流
- 读取网页文本/表格并在低 Token 消耗下执行表单填写
- 按需截图核验页面状态并监控 Token 节省量

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: > **AirBrowse** is a low-token browser automation MCP built for AI Agents. Powered by **Local DOM Distillation, Mul
> L35: 2. **Pick a mode & connect in one click**: Switch between **Managed Browser** and **Extension Mode** (127.0.0.1 loc
> L108: AirBrowse is built on `playwright-core` and complements Playwright MCP: let AirBrowse handle daily browsing, form 

## 星数曲线

```mermaid
xychart-beta
    title "aquelity/AirBrowse 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c33a3e8897a0` · [字段定义](../../DATASET.md)*
