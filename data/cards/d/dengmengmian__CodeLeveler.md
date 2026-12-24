# dengmengmian/CodeLeveler

⭐ 141 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/dengmengmian/CodeLeveler) · 个人维护 · 中文 README

**在本地仓库工作的终端编码 Agent，产出可审查的代码变更**

CodeLeveler 是一个在用户本地仓库内读取代码、编辑文件并运行测试的编码 Agent，以 CLI 与终端 UI 形式提供。用户可在终端中检查工具输出与 diff，通过 leveler resume 恢复历史会话，或用 leveler run 从脚本直接执行任务；另有 /goal 以验收标准驱动目标，以及内置浏览器工具自动化页面操作。权限分 Auto/Restricted/Full 三档，会话记录保存在本机，模型请求发往用户配置的 provider。安装脚本支持 macOS 与 Linux x86_64，并提供 Homebrew 与 Windows Release 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先：编辑与测试在用户工作区内进行，变更可审查
- CLI 直接运行任务（leveler run）与 /goal 验收标准驱动两种入口
- 三档权限模式（Auto/Restricted/Full），安装包带 SHA-256 校验
- 支持 BigModel、DeepSeek、Moonshot/Kimi、OpenAI、Anthropic 及 OpenAI 兼容接口

## 适用场景

- 让 Agent 在本地项目中查找并修复失败的测试
- 以验收标准为目标驱动长任务的执行
- 自动化浏览器页面操作并保持会话隔离
- 在脚本中无人值守地运行编码任务

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A coding agent that works in your local repository
> L8: CodeLeveler reads code, edits files, and runs tests in your local workspace. Inspect tool output and diffs in the te

## 星数曲线

```mermaid
xychart-beta
    title "dengmengmian/CodeLeveler 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 139 --> 165
    line [163, 162, 150, 141, 141]
```

2026-11-25 163 → 2026-12-24 141（-22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6076d87662f4` · [字段定义](../../DATASET.md)*
