# digita1web/Colmena

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/digita1web/Colmena) · [官网](https://digita1web.github.io/Colmena/) · 组织维护

**面向 DeepSeek 的终端/VS Code 编程 agent，交付前自动跑测试检查**

一个以 DeepSeek 模型为后端的编程 agent，提供终端 CLI 与 VS Code 扩展两种形态，界面与文档以西语为主（可切英语）。核心机制：agent 声称完成任务后必须先通过项目自身的测试、lint 与类型检查（自动探测 package.json、pytest、ruff、cargo、go），并对每个改动做安全审查（硬编码密钥、可变文本拼接命令、已知漏洞依赖）；大改动由只读的第二 agent 用更强模型复查；每项任务输出按 ISO/IEC 25010:2023 组织的 Markdown/JSON 报告。限制：需 Node.js 22+ 与 DeepSeek API key，不含其他模型后端说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务关闭前强制通过测试、lint 与类型检查，自动探测 package.json/pytest/ruff/cargo/go
- 每次改动做安全审查：密钥泄漏、六种语言的可变文本命令、漏洞依赖
- deepseek-v4-pro 只读子 agent 复查大改动并规划任务
- MCP 连接器：GitHub/Supabase/Cloudflare/Vercel 等，写操作需用户授权

## 适用场景

- 让 agent 修 bug 或写功能，并要求提交前测试通过
- 在西语/西语团队的开发环境中使用编程助手
- 控制 DeepSeek API 开销与上下文占用（token/缓存/费用统计）

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  El agente de programación con IA para DeepSeek que no entrega código sin probarlo.
> L18: Un modelo de IA puede escribir código que parece correcto y no funciona, y decir con toda seguridad que terminó. Co
> L34: Necesitas Node.js 22 o superior y una clave de la API de DeepSeek.

## 星数曲线

```mermaid
xychart-beta
    title "digita1web/Colmena 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e4edb889e9df` · [字段定义](../../DATASET.md)*
