# webinadvance/zytto

⭐ 7 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/webinadvance/zytto) · [官网](https://pypi.org/project/zytto/) · 组织维护

**在 Claude Code 等编程 CLI 发送前遮蔽本机隐私数据的工具**

本地运行的隐私遮蔽层：启动 Claude Code、Antigravity CLI 或 Codex CLI 前，将姓名、电话、地址、密码等私密值替换为占位符，AI 云端只见占位符，回复返回时还原真实值。检测在本地完成，不确定时弹窗询问用户；提供扫描文件夹、审计外发内容、清除记录等命令，并支持 MCP 服务器的匿名化与启停管理。官方标注为 beta，自述不能发现全部隐私数据，不应作为唯一防护手段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地检测并在发送前将隐私值替换为占位符，回复自动还原
- 支持 Claude Code、Antigravity CLI、Codex CLI（实验性）三种客户端
- zytto check/zytto watch 审计会话中实际外发的内容
- MCP 服务器匿名化并支持勾选启停

## 适用场景

- 在本地代码含客户或同事信息时继续使用编程 CLI 助手
- 审计 AI 会话中哪些内容离开了本机
- 扫描文件夹并挑选需要隐藏的敏感内容

## 场景标签

 · 领域:开发者工具/隐私

## 证据(README 行号)

> L5: Zytto masks private data on your computer before Claude Code, Antigravity CLI and Codex CLI send it.
> L6: The AI works with placeholders. You see the real values.

## 星数曲线

```mermaid
xychart-beta
    title "webinadvance/zytto 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 5, 6, 7, 7]
```

2026-12-28 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `b0ea67334049` · [字段定义](../../DATASET.md)*
