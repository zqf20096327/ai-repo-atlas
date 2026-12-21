# dengmengmian/CodeLeveler

⭐ 141 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/dengmengmian/CodeLeveler) · 个人维护 · 中文 README

**在本地仓库内工作的编码 Agent 终端工具**

以 Rust 编写的终端 UI 编码 Agent：读取代码、编辑文件并运行测试，改动以可审查的 diff 形式呈现，支持会话恢复（resume）、目标驱动任务（/goal）与 CLI 直接执行任务（leveler run）。模型理解与执行由模型负责，工具层提供事实、权限、安全与持久化环境。提供 Auto/Restricted/Full 三档权限模式，会话记录留在本机。安装支持 macOS、Linux 与 Windows x86_64，安装包带 SHA-256 校验。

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

- 终端 UI 交互与 CLI 直接运行任务、会话恢复（resume）三种入口
- Auto/Restricted/Full 三档权限模式，受限命令基于 bubblewrap（Linux）
- 支持 BigModel、DeepSeek、Moonshot/Kimi、OpenAI、Anthropic 及 OpenAI 兼容服务
- 安装包 SHA-256 校验，支持 Homebrew 与官方安装脚本

## 适用场景

- 让 Agent 在本地项目中查找并修复失败的测试
- 在终端中交互式检查与修改项目代码，审查每步 diff
- 在脚本中直接运行带验收标准的编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A coding agent that works in your local repository
> L8: CodeLeveler reads code, edits files, and runs tests in your local workspace. Inspect tool output and diffs in the te

## 星数曲线

```mermaid
xychart-beta
    title "dengmengmian/CodeLeveler 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 139 --> 165
    line [163, 162, 150, 141, 141]
```

2026-11-22 163 → 2026-12-21 141（-22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `33f800592084` · [字段定义](../../DATASET.md)*
