# edwardjones7/keepos

⭐ 6 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/edwardjones7/keepos) · 个人维护

**在 Obsidian 库内常驻运行的个人 Telegram AI agent**

在用户本机的 Obsidian 库内以 headless Claude Code 为运行时启动 agent，通过 Telegram 单用户 bot 交互；每次消息或定时任务都是一次运行，回答前读取库内笔记，结束时把持久事实写回 markdown 文件。支持 cron 格式的定时任务文件、各自持有记忆的专家 agent、遇到验证码/登录时生成 /live 页面让人从手机接管浏览器，以及把任意库渲染为 3D 笔记图谱。不带向量数据库，靠 Grep/Glob 检索笔记。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 headless Claude Code 为运行时，单队列串行运行避免 git 冲突
- 库即记忆：人格、专家 agent、任务均为 markdown 文件，每轮重新读取
- 专家 agent 用 note 定义（模型、工具白名单、记忆文件、可嵌套团队）
- /live 浏览器交接页：随机 secret + 私网绑定 + 默认关闭

## 适用场景

- 从手机 Telegram 与常驻在个人笔记库上的 agent 对话
- 用 markdown 定时任务让 agent 定期提醒或汇报
- 把 Obsidian 笔记库渲染成 3D 图谱浏览

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: KeepOS runs Claude Code headless inside an Obsidian vault, on your own machine, and you talk to it from Telegram. Th
> L75: **Claude Code is the runtime.** There's no agent framework here. `claude -p --output-format stream-json` already ha

## 星数曲线

```mermaid
xychart-beta
    title "edwardjones7/keepos 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-13", "2026-12-21"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-11-29 3 → 2026-12-21 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `83370231d0c6` · [字段定义](../../DATASET.md)*
