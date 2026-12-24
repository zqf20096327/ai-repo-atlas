# AlysisAi/AlysisCode

⭐ 254 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/AlysisAi/AlysisCode) · [官网](https://alysisai.com) · 组织维护

**定时自主运行的 AI agent 团队：写代码与办公文档**

Alysis 是一组可定时自主工作的 AI agent（Owls），每只 owl 在云端或本机拥有自己的计算机环境，按例程执行周期任务（如发票核对、竞品价格监测、邮件草拟），并提供浏览器控制与审批模式。配套产品包括编辑代码仓库、运行测试、支持 diff 审查与检查点恢复的 Code，以及生成文档、表格、幻灯片与 PDF 的 Work；开源引擎以 alysis CLI 形式在终端运行，默认沙箱执行 shell 命令，提供 macOS/Windows 安装包与脚本安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Owls 定时例程：每只 owl 独立计算机环境，支持云/本机运行选择
- Code 打开仓库编辑文件、运行测试、diff 审查与检查点恢复
- Work 在同一聊天中生成并迭代文档/表格/幻灯片/PDF
- CLI 默认沙箱 shell 命令，严格模式下无后端则拒绝执行

## 适用场景

- 每周自动核对发票与报价单并起草差异说明给供应商
- 定时监测竞品定价页并汇报变化
- 对话式修复代码仓库中的 bug 并附带失败测试
- 在聊天中对比多家供应商报价并生成对比表格

## 场景标签

`GUI 自动化` `编码 Agent` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8:  Each owl has its own computer, remembers your instructions and can work on a schedule.
> L55: The open-source engine behind Alysis runs in your terminal as `alysis`. Both installers set up Python for you.
> L73: Run `alysis` in your project folder. For Alysis credits, use `alysis login` first. Setup also supports your own API

## 星数曲线

```mermaid
xychart-beta
    title "AlysisAi/AlysisCode 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 229 --> 255
    line [232, 231, 232, 233, 235, 236, 237, 238, 240, 241, 242, 243, 244, 245, 244, 245, 246, 245, 246, 248, 250, 252, 253]
```

2026-11-25 232 → 2026-12-24 253（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ba3f1714ccbf` · [字段定义](../../DATASET.md)*
