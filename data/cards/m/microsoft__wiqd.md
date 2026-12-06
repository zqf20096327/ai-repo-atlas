# microsoft/wiqd

⭐ 51 · PowerShell · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/microsoft/wiqd) · 组织维护

**为开发者提供构建与发布 Microsoft 365 Copilot 插件的命令行与引导式体验**

WIQD 是面向 Microsoft 365 Copilot 插件全生命周期的开发工具，覆盖创建、组合（skills、connectors、可选 declarative agent）、校验、预配、打包、分享与发布。提供两种使用方式：与 WIQD 自然语言对话（经由 GitHub Copilot CLI 或 Claude Code 的 coding-assistant 插件承载），或在终端/CI 中直接运行 wiqd CLI 命令。内置 LSP 支持在 VS Code 中实时校验 manifest，支持 npm 扩展机制与 YAML 定义的 agent 质量评估套件。CLI 经 npm 分发但源码闭源，仓库托管文档与安装脚本；遥测默认开启，提供统一关闭方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖插件创建、校验、预配、打包、分享、发布的完整生命周期命令
- 经 GitHub Copilot CLI / Claude Code 插件提供自然语言引导式工作流
- LSP 实时 manifest 校验与 static/deep/source/package/marketplace 多种校验模式
- YAML 定义的对已部署 declarative agent 的质量评估

## 适用场景

- 开发并校验 Microsoft 365 Copilot 插件包
- 在 CI 脚本中自动化插件的预配、打包与分享流程
- 对插件中的 declarative agent 组件运行质量评估
- 向组织应用目录提交插件并获取管理员审批

## 场景标签

 · 领域:开发者工具/插件开发

## 证据(README 行号)

> L7: **WIQD (Work IQ Dev Tools) is the agentic experience for the end-to-end Microsoft 365
> L8: Copilot plugin lifecycle: build, improve, preview, and publish.** A plugin is the
> L12: WIQD or run the same lifecycle commands directly in your terminal and CI.
> L27: WIQD's primary experience is a **coding-assistant plugin** for GitHub Copilot CLI

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/wiqd 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-19", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 37 --> 52
    line [41, 38, 45, 46, 47, 48, 49, 51, 51]
```

2026-11-02 41 → 2026-12-06 51（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2d2b41b0efa5` · [字段定义](../../DATASET.md)*
