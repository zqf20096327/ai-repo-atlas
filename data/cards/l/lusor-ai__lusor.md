# lusor-ai/lusor

⭐ 261 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/lusor-ai/lusor) · [官网](https://lusor.ai) · 组织维护

**让 coding agent 与代码驱动真实 iOS/Android 应用并抓取数据**

Lusor 提供本地 CLI（npx lusor-ai）、TypeScript SDK 与远程 MCP 服务器三种入口，把真实手机（自有设备或云端 Lusor Phone）接入 Claude、ChatGPT、Cursor、Codex 等七种 AI 应用，执行 scrape、crawl、交互与视频采集。核心机制是确定性 Playwright 风格 page.* 脚本加 Pi agent 兜底：屏幕可预测时走代码与 { ref, seq } 快照引用，布局变化时移交 agent。仓库另含 MIT 许可的 App Skills（单应用操作手册）与 Kits（可运行任务）。iPhone 本地控制需 Mac + Xcode；云端手机为每月 $40 的付费服务；README 注明开源 CLI 本身未经基准测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性 page.* 脚本 + Pi agent 兜底的分级执行，带 StaleRefError 失效检测
- 远程 MCP 服务器（mcp.lusor.ai）接入七种 AI 应用，无需向 AI 应用暴露 key
- MIT 许可的 App Skills 与 Kits 层，含输出 JSON Schema 与人工审批暂停门
- 本地 --record 保存 recording.mp4 与 steps.json 动作轨迹

## 适用场景

- 让 Claude/Cursor 等 coding agent 操作真机上的 App 完成任务
- 抓取移动应用页面数据为 markdown/JSON 供 agent 使用
- 用 Kits 做移动端结账流程 QA 与价格比较

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: **Drive real iPhone and Android apps from Claude, ChatGPT, Cursor, Codex, Grok, Hermes, or Pi, or from code with `@
> L33: Lusor runs on the Pi coding agent runtime (`@earendil-works/pi-coding-agent`). One shared `InteractEngine` narrow w
> L156: - **Seven AI apps, one setup.** Connect Claude, ChatGPT, Cursor, Codex, Grok, Hermes, or Pi over MCP, or install K

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/lusor 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 140 --> 435
    line [164, 297, 411, 390, 391, 388, 389, 256, 261]
```

2026-12-09 164 → 2026-12-19 261（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `94267bb52c1c` · [字段定义](../../DATASET.md)*
