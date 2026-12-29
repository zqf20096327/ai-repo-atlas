# dengmengmian/CodeLeveler

⭐ 141 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/dengmengmian/CodeLeveler) · 个人维护 · 中文 README

**本地仓库内工作的编码 Agent CLI，改动可审查**

在本地工作区读取代码、编辑文件并运行测试的编码代理：终端 UI 中检查工具输出与 diff，支持会话恢复与 CLI 直接运行任务。提供桌面端安装包、SHA-256 校验、三种权限模式（Auto/Restricted/Full），会话记录留在本机，模型请求发往所配置的 provider。支持 BigModel、DeepSeek、Moonshot/Kimi、OpenAI、Anthropic 及 OpenAI 兼容接入。含持久化 Bots 分组协作机制（角色、委派、权限交集、任务证据与用量阈值）。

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

- 本地工作区内读取代码、编辑文件、运行测试，改动可审查
- 终端 UI + CLI 两种入口，支持会话恢复（leveler resume）与 /goal 验收式任务
- 持久化 Bots：2–12 个 Bot 分组、角色/leader 委派、权限交集与任务证据
- 三级权限模式，会话记录留在本机

## 适用场景

- 让 Agent 在本地项目中查找并修复失败的测试
- 以 CLI 脚本方式自动执行代码任务
- 多 Bot 分工协作（开发/审查）并跟踪任务用量与证据
- 限制网络与文件系统访问的受控开发环境

## 场景标签

`编码 Agent` `代码审查` `模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A coding agent that works in your local repository
> L8: CodeLeveler reads code, edits files, and runs tests in your local workspace. Inspect tool output and diffs in the te

## 星数曲线

```mermaid
xychart-beta
    title "dengmengmian/CodeLeveler 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-20", "2026-12-29"]
    y-axis "stars" 139 --> 164
    line [162, 150, 141, 141]
```

2026-11-30 162 → 2026-12-29 141（-21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `55f479bd5111` · [字段定义](../../DATASET.md)*
