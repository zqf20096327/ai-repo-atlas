# cnanjie22/anxiansheng

⭐ 3 · Python · 推送 2026-11-28 · [GitHub](https://github.com/cnanjie22/anxiansheng) · 个人维护 · 中文 README

**把直播/小红书/公众号运营经验做成 AI Agent 可执行的技能包**

包含三个 SKILL.md 技能插件的仓库：直播运营作战手册（脚本、话术、复盘、起号）、小红书视觉风格包（批量封面、违禁词自检）、公众号发稿流水线（md 转微信排版、草稿同步）。安装方式为 Codex 插件市场命令或 git clone 后把技能目录拷入 Codex/Claude Code/Cursor 的技能路径。附带零依赖 Python 脚本，CI 覆盖 Python 3.8/3.10/3.12 冒烟测试，三个插件均通过官方 validator 校验，各插件独立 MIT 授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个插件：直播运营、小红书视觉风格、公众号发稿流水线
- 技能目录兼容 Codex、Claude Code、Cursor 三个平台路径
- 附带 Python 脚本，要求只用标准库或声明依赖
- 插件通过官方 validator 校验并有 CI 冒烟测试

## 适用场景

- 让 AI 按流程生成直播脚本与复盘
- 批量生成小红书封面并做违禁词自检
- 把 markdown 文稿转成微信排版并同步草稿箱

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L5: **把实战经验，做成 AI Agent 能直接执行的技能包**
> L51: |Codex|`~/.codex/skills/`|
> L57: **技能（Skill）** 和 **提示词（Prompt）** 的区别：提示词是一次性的，技能是可被 AI 自主发现、组合、复用的工作流单元。

## 星数曲线

```mermaid
xychart-beta
    title "cnanjie22/anxiansheng 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4c664f350212` · [字段定义](../../DATASET.md)*
