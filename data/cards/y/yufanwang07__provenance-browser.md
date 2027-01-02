# yufanwang07/provenance-browser

⭐ 11 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yufanwang07/provenance-browser) · [官网](https://pypi.org/project/provenance-browser/) · 个人维护

**为 AI agent 提供省 token 的浏览器操作工具**

面向 AI agent 的浏览器操作工具，提供 CLI、MCP 服务器、Python API 与 Chrome 扩展四种形态。驱动用户已登录的 Chrome（专用标签组）或私有 headless Chromium，运行单个常驻 daemon；页面转为带元素引用（如 e12）的短文本快照，动作只返回变化内容，仅当文本不足时才发送裁剪截图。安装后可一键为 Claude Code、Codex、Gemini CLI、Cursor 等 agent 工具配置接入，并提供与其他浏览器 harness 的基准测试结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、MCP 服务器、Python API、Chrome 扩展四种使用形态
- 页面转为带元素引用的短文本快照，动作只返回变化内容
- 文本不足时才发送裁剪截图以节省 token
- 一条命令为多个 agent 工具（Claude Code/Codex/Gemini CLI/Cursor 等）完成配置

## 适用场景

- 让 Claude Code 或 Codex 等 agent 自动化操作浏览器
- 在保留登录态的 Chrome 中执行网页任务
- 跑批量网页操作并按关键词抓取页面文本

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Fast, low-token browser tool for AI agents — CLI, MCP server, Python API, and Chrome extension.
> L11: Drives your own logged-in Chrome (in a dedicated tab group) or a private headless Chromium over one warm daemon. Pa
> L24: provenance-browser setup all --prefer  # Claude Code, Codex, Provenance, agy, Gemini CLI, Cursor

## 星数曲线

```mermaid
xychart-beta
    title "yufanwang07/provenance-browser 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-28", "2027-01-02"]
    y-axis "stars" 4 --> 13
    line [5, 9, 12, 12]
```

2026-12-14 5 → 2027-01-02 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `58cee288fa5d` · [字段定义](../../DATASET.md)*
