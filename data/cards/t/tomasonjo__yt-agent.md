# tomasonjo/yt-agent

⭐ 4 · Python · 推送 2026-12-17 · [GitHub](https://github.com/tomasonjo/yt-agent) · 个人维护

**用定时 Claude Code 会话运营 YouTube Shorts 频道的脚手架**

一组围绕 Claude Code 定时会话的编排工具：夜间会话起草 Short、次夜会话以新视角审查后发布或扣留，运行间通过日志（tools/run.py）交接消息与待办，经验以 lesson 记录按步骤读取。记忆接口 tools/memory.py 以纯文本动词在文件与重建图上工作，图数据经 Relate 数据库读取；发布带签名守卫，未批准或已变更的内容拒发。不含渲染器，需用户让 agent 为自己的机器生成 render_cmd。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 夜写夜审的定时 Claude Code 会话与跨会话日志机制
- lessons/*.md 逐条经验记录，按步骤与 Short 读取
- approve 存文件签名，publish 拒发未批准或已变更内容
- mistake 重复出现即升级为 short.py audit 新检查项

## 适用场景

- 自动化运营一个 YouTube Shorts 频道的选题-制作-审查-发布流程
- 让无记忆的定时 agent 会话通过日志与图数据库保持状态延续
- 给素材库建索引并让 agent 逐帧查看、打标选镜头

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: A small harness for running a YouTube Shorts channel with scheduled Claude Code sessions: one night's session drafts
> L66: 5. Open the folder in Claude Code. Edit `CLAUDE.md` → "The owners' rules" and `lessons/` to your own rules, and fil
> L71: Python 3.10 or newer, standard library only. Try the state machine on the examples:

## 星数曲线

```mermaid
xychart-beta
    title "tomasonjo/yt-agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-01 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `91dd7fdb2ba7` · [字段定义](../../DATASET.md)*
