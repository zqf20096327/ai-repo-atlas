# claudioemmanuel/squeez

⭐ 266 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/claudioemmanuel/squeez) · 个人维护

**为 7 个 AI 编码 CLI 压缩工具输出的 hook 层**

以 hook 形式嵌入 Claude Code、Copilot CLI、OpenCode、Gemini CLI、Codex CLI、Pi、Hermes 七个 agent CLI，在模型读取前压缩命令输出、重复读取、截图与重复结果。机制包括 60+ 程序处理器与 41 条过滤规则、MinHash 跨调用去重、按上下文占用自适应强度、被丢弃内容可经 squeez_retrieve 找回、净损失改写拒绝与出错时回退原始输出。Rust 单二进制、零运行时依赖，另提供 MCP 服务器暴露 18 个只读工具与节省量统计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bash 输出压缩：60+ 程序处理器、41 条过滤规则、日志模板化与相关性截断
- 压缩可逆：被丢弃内容可经 squeez_retrieve 展开、squeez_stash_search 语义查找
- 自适应强度与预算监控：按上下文占用切换 Full/Ultra，统计节省 token 与费用
- 提供 MCP 服务器（18 个只读工具）与 JSON/OTLP 指标导出

## 适用场景

- 在使用 Claude Code 等 agent CLI 时降低上下文窗口占用
- 统计并展示团队使用 AI 编码 CLI 的 token 节省量
- 为高频输出的构建/测试工具编写自定义过滤规则

## 场景标签

 · 领域:开发者工具/AI 编码 CLI 上下文管理

## 证据(README 行号)

> L14: It sits in the hooks of seven agent CLIs (Claude Code, GitHub Copilot CLI, OpenCode, Gemini CLI, OpenAI Codex CLI, 
> L12: **squeez decides what tool output reaches your AI coding agent's context — and shows you what that saved.**

## 星数曲线

```mermaid
xychart-beta
    title "claudioemmanuel/squeez 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 235 --> 268
    line [237, 239, 241, 242, 244, 247, 249, 250, 253, 254, 256, 257, 258, 261, 260, 263, 265, 266, 266]
```

2026-11-20 237 → 2026-12-19 266（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a3bb2ab541c3` · [字段定义](../../DATASET.md)*
