# sktkkoo/Yorishiro

⭐ 88 · TypeScript · MIT · 推送 2026-11-15 · [GitHub](https://github.com/sktkkoo/Yorishiro) · 个人维护

**让 Claude Code/Codex 等终端 agent 以 VRM 形象同框栖居的 macOS 终端**

一款 macOS 终端应用，在终端内运行用户已装的 Claude Code 或 Codex，并在旁边呈现配套 VRM 角色回应 agent 状态：思考时视线游移、出错时表情变化、需审批时灯光提示。agent 与用户共享同一环境，可实时改灯光、场景与 UI；除核心外的部分通过六类 pack（persona/scene/effect/ui/ambient-ui/amenity）持久扩展，可经对话重写并热加载，一键回退。用户 pack 为本地可信代码，无沙箱，也无公共 pack 注册表。提供 Homebrew/DMG 安装与源码运行两种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端内本地运行 Claude Code 或 Codex，按可用性自动选择启动的 agent
- VRM 角色（内置 Yori）呈现 agent 思考/出错/审批等状态，环境实时可变
- 六类 pack 体系：可经对话创建/改写人格、场景、UI 等，支持热加载与一键回退
- Codex 支持语音对话（GPT Live）、屏幕/摄像头共享与 agent 指点

## 适用场景

- 希望终端里的 coding agent 有可视化形象和状态反馈
- 通过对话定制 agent 人格、场景与 UI 并即时生效
- 用外部终端连接已运行的 Yorishiro 会话继续工作
- 与 Codex 进行语音或屏幕共享的多模态协作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  A terminal your AI inhabits
> L33: Yorishiro runs Claude Code or Codex locally inside its terminal.
> L157: Everything in Yorishiro is composed of **packs**. There are six types:

## 星数曲线

```mermaid
xychart-beta
    title "sktkkoo/Yorishiro 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-29"]
    y-axis "stars" 81 --> 89
    line [82, 83, 85, 86, 82, 86, 88, 88]
```

2026-10-27 82 → 2026-11-29 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `aadd026b5008` · [字段定义](../../DATASET.md)*
