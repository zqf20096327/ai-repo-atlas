# webkubor/logo-brand-designer

⭐ 67 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/webkubor/logo-brand-designer) · [官网](https://webkubor.github.io/logo-brand-designer/) · 个人维护 · 中文 README

**给 AI 助手用的 Logo 设计技能，交付透明底 SVG**

以 agent 技能（.skill 包）形式分发的 Logo 设计流程：引导 Codex、Claude Code 等 AI 助手按四阶段执行——黑白轮廓候选并排比较、配色依据与小尺寸效果、质感与整体风格确认、透明 SVG 与颜色规范交付及实装验收。配套 Python CLI 与评审工作台，支持 MUSE AV 账号托管的批量任务（任务 UUID 接续）与本地 serve 模式；CLI 与离线评审工具需 Python 3.9+。安装方式为 git clone 指定版本后运行 install.sh。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分阶段评审流程：轮廓→配色→质感→实装验收
- 提供 Python CLI 与托管/本地两种评审工作台
- 交付透明底 SVG、颜色规范与真实截图
- MUSE AV 账号凭据（MUSEAV_LOGO_AGENT_TOKEN）支持批量任务

## 适用场景

- 给新产品设计 Logo 并获得多轮候选比较
- 更新旧标识或适配插件侧栏、浏览器标签等场景
- 通过工作台批量发起多个项目的 Logo 任务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: 这是给 Codex、Claude Code 等 AI 助手使用的设计技能。适合给新产品设计 Logo、更新旧标识，或把现有标识适配到插件侧栏和浏览器标签。
> L25: 用 `./install.sh --list` 查看安装位置。CLI 和离线评审工具需要 Python 3.9+。
> L38: 在 Logo 工作台用 MUSE AV 账号登录，发起单个或批量任务。把任务 UUID（唯一标识）交给 Agent，Agent 可接续需求、提交候选和记录进度。评审者在浏览器逐步确认形态、配色、质感、风格。

## 星数曲线

```mermaid
xychart-beta
    title "webkubor/logo-brand-designer 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03"]
    y-axis "stars" 59 --> 68
    line [60, 67, 67]
```

2026-11-27 60 → 2026-12-03 67（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `59fd5b328cbf` · [字段定义](../../DATASET.md)*
