# andykear/Peer

⭐ 33 · Python · CC-BY-4.0 · 推送 2026-11-30 · [GitHub](https://github.com/andykear/Peer) · [官网](https://www.clockworkct.co.uk) · 个人维护

**让 Claude 像独立思考同事一样讨论的 Claude Code 技能**

一个单文件 SKILL.md 形式的 Claude Code 技能，安装到 ~/.claude/skills/ 后改变 Claude 的回答行为：先做判断再回答、必要时追问关键事实、在被无理由反驳时坚持立场、在有新论据时更新观点、去掉奉承与装饰性列表。作者用 144 组对照对话及三轮复测验证效果，并说明评委为 Claude 模型、仅在 Claude Code 中测试等局限；同时在 CLAUDE.md 加一行可提高技能自动加载率。CC BY 4.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 SKILL.md 安装，另需在 CLAUDE.md 加一行触发指令
- 行为机制：先判断、追问关键事实、无新论据不妥协、有新论据即更新
- 附三轮 288 次对话的对照测试记录与复现脚本
- 支持 /peer 直接调用，也可粘贴到 ChatGPT/Cursor 自定义指令

## 适用场景

- 想找个能反驳我的 AI 讨论伙伴来打磨方案
- 减少 Claude 的迎合式回答和空洞列表输出
- 在决策讨论前让它先指出缺失的关键信息

## 场景标签

`提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: Peer makes Claude work more like an experienced colleague you can use as a sounding board, so you can work through
> L101: The skill is one file, SKILL.md. In Claude Code it goes in `~/.claude/skills/peer/`:
> L107: Then add this line to your `~/.claude/CLAUDE.md`. Without it, Claude loaded the skill by itself in only 12 of 34 t

## 星数曲线

```mermaid
xychart-beta
    title "andykear/Peer 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 16 --> 34
    line [17, 21, 26, 27, 28, 29, 30, 31, 32, 33, 33]
```

2026-11-14 17 → 2026-12-13 33（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a75bd63b0c90` · [字段定义](../../DATASET.md)*
