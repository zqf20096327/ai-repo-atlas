# educlopez/codevator

⭐ 65 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/educlopez/codevator) · [官网](https://codevator.dev) · 个人维护

**为 AI 编码 agent 播放背景音乐、agent 停止时静音的 CLI 工具**

通过给编码 agent 安装 hooks 实现：agent 开始工作时播放音乐，停止需要用户注意时音乐停止。提供 15 种内置音效（lofi、自然声、复古等 3 类）加 Spotify 集成，支持导入自定义音频。通过 npx 提供 CLI，支持 7 种 agent 后端，可安装 agent skill 让 agent 直接控制音量与播放，另有 macOS 菜单栏应用、配置预设与统计命令。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 工作状态驱动的播放/停止 hooks
- 15 种内置音效 + Spotify 集成 + 自定义音频导入
- 7 种 agent 后端支持（claude/codex/gemini/copilot 等）
- macOS 菜单栏应用与 profile 预设管理

## 适用场景

- 长时间等待 agent 编码时播放背景音乐
- 用声音提示替代盯着终端等 agent 完成
- 导入自己的音频文件作为工作音效

## 场景标签

 · 领域:开发者工具/编码体验

## 证据(README 行号)

> L6: Background music for your AI coding agent.
> L8: Agent starts working → music plays. Agent stops → music stops. Simple as that.
> L28: Supported agents: `claude` (default), `codex`, `gemini`, `copilot`, `cursor`, `windsurf`, `opencode`

## 星数曲线

```mermaid
xychart-beta
    title "educlopez/codevator 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 64 --> 66
    line [65, 65]
```

2026-11-07 65 → 2026-12-07 65（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `29f01dfe68e4` · [字段定义](../../DATASET.md)*
