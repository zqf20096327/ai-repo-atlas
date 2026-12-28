# guangxiangdebizi/waymark-browser

⭐ 4 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/guangxiangdebizi/waymark-browser) · [官网](https://pypi.org/project/waymark-browser/) · 个人维护 · 中文 README

**供编码 agent 驱动、人可随时接管的桌面浏览器**

基于 Electron 的桌面浏览器，设计顺序为本地自动化在前、AI 决策其次、人工兜底最后。agent（如 Claude Code、Codex、Cursor）在真实窗口中执行网页操作；用户可按 Pause AI 接管同一标签页，修复后交还。内置确定性本地自动化层（贝塞尔指针轨迹、拟人打字、本地 ddddocr 验证码识别）以零 token 成本运行；每个动作记录执行者、提供方与页面快照 SHA-256。多引擎（Chrome/Edge/Chromium/Firefox）并行、隔离配置文件、CDP 代理、MCP 与 CLI 接口。通过 pip 安装，MIT 许可，仅监听 127.0.0.1。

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

- 三层执行模型：本地自动化（0 token）→ agent 决策 → 人工接管
- 每个动作记录执行者、提供方与页面快照 SHA-256 的审计台账
- 可热插拔的指针/键盘/OCR/剪贴板能力槽（JS/Python 提供方）
- 支持 Claude Code、Codex、Cursor 多 agent 并发与隔离配置文件

## 适用场景

- 让编码 agent 自动填表、执行网页 QA 流程，中途人工修复后继续
- 多账号场景下用隔离配置文件并行运行多个 agent 任务
- 本地验证码与拟人化输入自动化，减少 LLM token 消耗
- 审计 agent 每一步网页操作的来源与页面快照

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A desktop browser your coding agent drives — and you can take over anytime.**
> L37: - **Automation first, AI second, people last**: pointer trajectories, human-paced typing, settling, isolated clipbo
> L83: Most agent browsers send every wait, scroll and retry to the LLM. Waymark puts a **deterministic local automation l

## 星数曲线

```mermaid
xychart-beta
    title "guangxiangdebizi/waymark-browser 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2026-12-28 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `138b1b0ee460` · [字段定义](../../DATASET.md)*
