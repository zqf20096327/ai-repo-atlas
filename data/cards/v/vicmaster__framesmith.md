# vicmaster/framesmith

⭐ 19 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/vicmaster/framesmith) · [官网](https://framesmith.dev) · 个人维护

**MCP 服务器：让 AI 编码代理先产出可审阅的 UI 设计再写代码**

以 MCP 服务器形式接入现有 AI 编码客户端：代理先了解产品定位，按种子滚动生成设计方向，基于 11 种页面模式与 6 种手机/桌面屏幕模式构建 HTML/CSS 与开放 JSON 场景图，并通过 canvas_evaluate 质量门评分（对比度、AA 色对、空/加载状态、机器感特征检测），verdict 为 READY 后才交付；用户在浏览器查看器中逐元素评论，代理据此修改。另支持从已上线 HTML 导入并检测漂移、按内容哈希记录批准、提供 CLI 门禁接入 CI。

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

- 设计先行的流程：批准设计后才生成代码
- canvas_evaluate 质量门与 READY 判定机制
- 11 种页面模式、6 种手机与桌面屏幕模式作为起点
- 从单一 seed 生成含暗色主题的设计系统，色彩对 AA 构造保证

## 适用场景

- 让编码代理设计应用主界面并人工批准后再写代码
- 避免 AI 生成的 UI 千篇一律，按种子探索多种设计方向
- 通过质量门与 CI CLI 门禁约束 UI 交付标准

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **Your AI coding agent designs the screen before it writes the code.** framesmith is an open-source MCP server that 
> L7: It works with any MCP client: Claude Code, Codex, Cursor, Windsurf, VS Code, Claude Desktop, Gemini CLI and more. De
> L81: MCP client → stdio → framesmith server

## 星数曲线

```mermaid
xychart-beta
    title "vicmaster/framesmith 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-10", "2026-12-17", "2026-12-22"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-11-23 16 → 2026-12-22 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4eb790d90cd9` · [字段定义](../../DATASET.md)*
