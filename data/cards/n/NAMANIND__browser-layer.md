# NAMANIND/browser-layer

⭐ 8 · TypeScript · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/NAMANIND/browser-layer) · [官网](https://browserlayer.cloud) · 个人维护

**给 AI agent 用的终端浏览器：页面转短文本地图，省 token**

browser-layer 是面向 AI agent 的命令行浏览器工具：把页面渲染为带编号的短文本地图，agent 通过编号或名称操作，每次动作只返回变化内容而非整页或截图；列表与表格可转为记录，多地址并行抓取，超长答案分段落盘供 rg/sed 等读取。它驱动用户已有的 Chrome/Edge/Chromium，提供 CLI 与 MCP 两种接入方式，需 Node.js 22+，不规避反爬检测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 页面输出为带编号文本地图，动作只返回变化内容
- 列表抓取为记录，query 可汇总为带完整度说明的表
- CLI 与 MCP 双接入，npx skills 一条命令教 agent 用法
- 可 attach 已登录的本地 Chrome，登录/2FA 由用户完成

## 适用场景

- 让 Claude Code/Codex/Cursor 这类 agent 操作网页完成表单与检索
- 批量抓取列表页并汇总成表格记录
- 无头服务器上给 agent 提供浏览器能力
- 复用已登录的本地 Chrome 会话执行网页任务

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L15: - **Any agent.** A command-line tool for anything with a shell, one MCP tool for the rest, and one manual:
> L16:  `browser-layer help` and the agent skill are the same text.
> L91: For agents without a shell (the Claude app, the API), one tool, `browser`, takes the same command line:

## 星数曲线

```mermaid
xychart-beta
    title "NAMANIND/browser-layer 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12"]
    y-axis "stars" 3 --> 9
    line [4, 6, 7, 8, 8]
```

2026-12-03 4 → 2026-12-12 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `629eae5bdbc7` · [字段定义](../../DATASET.md)*
