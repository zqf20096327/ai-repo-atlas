# UNLINEARITY/dsh-code

⭐ 50 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/UNLINEARITY/dsh-code) · 个人维护 · 中文 README

**面向终端的 DeepSeek Harness 编码交互界面**

DSH-Code 是 DeepSeek Harness（dsh）的终端编码界面，以 out-of-tree 插件形式基于官方 @deepseek-ai/dsh-base 构建，复用其 Agent、Session、工具、权限、沙箱、上下文压缩与插件服务。功能覆盖会话创建/恢复/分叉/导出、按会话选择 Agent Preset、/model 管理提供商与 API 密钥、模型切换动画、/diff 与 /review 代码审阅、排队与转向消息、子代理与后台任务，以及完整的斜杠命令与按键绑定。依赖 Node >=24.9.0 与预览版 dsh CLI；未配置模型时仍可使用非模型功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 复用 DeepSeek Harness 的 Agent、会话、权限、沙箱与插件服务
- 会话恢复/分叉/Markdown 导出与 token 用量四桶统计
- /diff 与只读 /review 代码审阅，输出 P0-P3 优先级结论
- 排队与转向消息两种回合中输入方式

## 适用场景

- 在终端完成从编写代码到审阅变更的完整流程
- 管理多个模型提供商、API 密钥与端点
- 在任务运行中插入排队或转向消息修正方向
- 按会话恢复 Agent Preset 与模型选择

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: **DSH-Code is a terminal coding interface for DeepSeek Harness (`dsh`).** It is composed as an out-of-tree bundle o
> L25: Requires Node `>=24.9.0` and the preview `dsh` CLI (current release line: `@deepseek-ai/dsh@0.2.2-rc.5`). You can s

## 星数曲线

```mermaid
xychart-beta
    title "UNLINEARITY/dsh-code 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-20", "2026-11-23", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 41 --> 52
    line [43, 44, 42, 48, 47, 48, 49, 50, 51, 50, 50]
```

2026-10-29 43 → 2026-12-01 50（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a8c0d419e70e` · [字段定义](../../DATASET.md)*
