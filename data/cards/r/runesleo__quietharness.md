# runesleo/quietharness

⭐ 718 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/runesleo/quietharness) · [官网](https://leolabs.me) · 个人维护 · 中文 README

**给 AI 编程 Agent 加可靠工作边界的开源一人公司操作系统**

QuietHarness 为 Claude Code、Codex、Cursor 三类 AI 编程客户端提供一层约 1,604 字节的共享行为规则（Core），通过安装脚本写入各客户端的项目配置文件，约束 Agent 保留无关改动、按风险验证、对不可逆动作先确认，并支持 dry-run、备份与回滚。仓库还包含 OPC First Workflow 离线演示（仅需 Git 与 Python 3 标准库）、任务记录示例、会话收尾协议及多个独立业务工具仓库的导航。安装器默认预览，需 --apply 才写入；Windows PowerShell 安装器尚未提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 为 Claude Code、Codex、Cursor 提供同一组 2,318 字节内的常驻配置模板
- 安装器支持 dry-run、时间戳备份与逐目标回滚，不联网、不登录账号
- OPC First Workflow 离线演示只需 Git 与 Python 3 标准库，无需 API Key
- 提供任务记录 schema、单 Writer 写锁与六步会话收尾协议文档

## 适用场景

- 让 AI 编程 Agent 不覆盖已有改动、运行测试后才报告完成
- 在隔离项目中先试用再应用到日常开发环境
- 跨 Claude Code、Codex、Cursor 复用同一套执行边界
- 导出多家 AI 客户端本地聊天记录为统一 Markdown

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: |让 Claude Code、Codex 或 Cursor 更可靠地完成任务|Core：隔离试用|可独立安装|
> L51: ## QuietHarness Core：可靠执行基础层
> L57: QuietHarness 不会给每个请求套一层仪式，也不是要求你复制我的私人系统。它把我长期使用后仍值得保留的行为压缩成 1,604 字节共享 Core，并提供 dry-run、备份、隔离测试和可逆安装。

## 星数曲线

```mermaid
xychart-beta
    title "runesleo/quietharness 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-18", "2026-12-19", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 714 --> 719
    line [715, 716, 717, 718, 717, 718, 718]
```

2026-12-04 715 → 2027-01-02 718（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c24698792768` · [字段定义](../../DATASET.md)*
