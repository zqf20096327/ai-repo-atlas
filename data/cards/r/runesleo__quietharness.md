# runesleo/quietharness

⭐ 713 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/runesleo/quietharness) · [官网](https://leolabs.me) · 个人维护 · 中文 README

**AI 一人公司的开源工作系统与 Agent 工作边界工具**

QuietHarness 面向借助 AI 独立经营研究、内容、产品与商业化的个人，把可复用的工作方式整理为多个模块：Core 给 Claude Code/Codex/Cursor 三类编程 Agent 提供 1,604 字节的共享行为边界（dry-run、备份、隔离安装、风险确认）；另有 OPC First Workflow 离线实验、多 Agent 治理实验层、注意力入口与聊天导出等分支。只需 Git 与 Python 3 标准库即可运行示例，安装器不联网、不需要 API key，提供备份与回滚。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,604 字节共享 Core，为 Claude Code/Codex/Cursor 提供同一组可靠性边界
- 隔离试用：先 dry-run 预览，--apply 才写入，覆盖前自动创建时间戳备份
- OPC First Workflow 离线实验无需 API Key、账户或网络请求
- 安装器不联网、不登录账号，verify.sh 提供可重复的仓库契约检查

## 适用场景

- 为正在使用的 AI 编程 Agent 补一层文件覆盖、测试验证与危险操作确认的边界
- 更换 Agent 客户端后复用同一套工作规则，不必重写
- 跑通一人公司从机会发现到内容交付的业务闭环实验
- 把多家 AI 工具的聊天记录导出为统一 Markdown 做跨工具上下文沉淀

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 这是一个持续建设的 **AI 一人公司（One-Person Company / OPC）** 开源总入口。我把机会发现、信息研究、文字和视频生产、产品开发、分发增长、业务运营以及 Agent 协作中的可复用能力逐步整理出来。
> L47: > 给你已经在使用的 AI 编程 Agent 装上一层极小、可回滚的工作边界：先看现状、保留无关改动、按风险验证、对不可逆动作先确认。
> L181: Claude Code、Codex 和 Cursor 都能获得同一组核心可靠性行为，但你只需要安装自己正在使用的客户端。Codex 直接读取 shared `AGENTS.md`，Claude Code 通过薄入口引用它；Cur

## 星数曲线

```mermaid
xychart-beta
    title "runesleo/quietharness 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-01"]
    y-axis "stars" 710 --> 714
    line [711, 713, 713]
```

2026-11-27 711 → 2026-12-01 713（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5a34296f8071` · [字段定义](../../DATASET.md)*
