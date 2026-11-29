# FFatTiger/hob

⭐ 104 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/FFatTiger/hob) · 个人维护 · 中文 README

**自托管个人 AI 助手：后台任务、多助理协作、行动前确认**

运行在自己机器或服务器上的单用户个人助手（Node.js 22+）。主助理可创建多个分工助理，各自带规则、技能与定时任务；长任务转为后台 job 并以卡片展示实时日志，助理间可用委托卡协作，可组成团队群组处理话题。规则机制决定哪些操作需用户确认，确认可存为新规则。完成的工作可沉淀为版本化技能。支持插件市场（MCP 工具与 provider 插件）、知识库、网页搜索、本地密码库、云端桌面、移动端 PWA。中英文界面，数据集中于 HOB_HOME 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多助理分工与委托，可组成团队群组协作处理话题
- 全局与助理级规则控制哪些操作需人工确认，确认可固化为规则
- 后台任务以 job 卡展示实时日志，可中途追加指令或停止
- 插件市场含 MCP 自定义插件与社区 provider 插件，兼容 OpenCode 插件

## 适用场景

- 把重复性工作交给后台任务自动执行，敏感操作前人工确认
- 让多个专职助理组成团队分工完成一个项目
- 绑定知识库并让助理回答时引用来源
- 在手机浏览器/PWA 上随时查看任务进度并回复助理提问

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A self-hosted personal assistant. Tell it what you need: it handles small things on the spot,
> L21: - **You talk to assistants.** Each assistant has its own duties, rules, skills and schedules. It handles small requ
> L55: - **Models**: built-in providers such as Anthropic, OpenAI, Google, DeepSeek and OpenRouter only need an API key; a

## 星数曲线

```mermaid
xychart-beta
    title "FFatTiger/hob 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 37 --> 110
    line [43, 58, 61, 63, 64, 65, 69, 70, 71, 77, 78, 80, 88, 95, 96, 103, 104]
```

2026-11-08 43 → 2026-11-29 104（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `95295190d8a1` · [字段定义](../../DATASET.md)*
